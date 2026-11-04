<a id="guide-topics"></a>
**In this section:** [URL Shrink Upgrade Sizing](URL%20Shrink%20Upgrade%20Sizing) (sections 2–4) · [URL Shrink Upgrade Runbook](URL%20Shrink%20Upgrade%20Runbook) (sections 5–8) · Related: [How URLs are shortened](How%20URLs%20Are%20Shortened)

This guide is for administrators and DBAs upgrading a database from a build before 1634. Three migrations, first shipped in builds 1626 and 1634, convert `dbo.urls.full_url` to **`nvarchar(850)`**, add a non-clustered index, `IX_urls_full_url`, and refresh the model snapshot. They run automatically as part of the normal solution upgrade and are designed to be safe on customer databases with very large `urls` tables (tens of millions of rows), but on large tables the upgrade can take a long time. This page explains what the migrations do; the [sizing page](URL%20Shrink%20Upgrade%20Sizing) estimates how long they take on your database, and the [runbook](URL%20Shrink%20Upgrade%20Runbook) gives the steps before, during and after. You don't need to be a SQL specialist to follow them, but some technical background helps. **Read them before you run the upgrade.**

> **Applies only if you are upgrading from a build before 1634.** From a build before 1626 the full conversion on this page runs; from 1626, which shipped the column as `varchar(1700)`, only the conversion to `nvarchar(850)` runs. The installer applies these migrations: they have no manual SQL scripts. Stable 1830's `UniqueUrlsFullUrlIndex` later rebuilds this index and deletes duplicate URL rows: see [What it does NOT do](#what-it-does-not-do).

> **Why `nvarchar`, not `varchar`?** An earlier build shipped this column as `varchar(1700)`, which stores only a single code page and silently corrupted non-Latin (e.g. **Greek**) SharePoint URLs to `?` — for example `…/Καλημέρα κόσμε.pdf` became `…/?a??µ??a ??sµe.pdf`. The column is now **`nvarchar(850)`**: `nvarchar` holds the full Unicode range, and 850 Unicode characters = 1700 bytes = the SQL Server non-clustered index-key limit, so the column stays index-seekable. Both supported upgrade-from states reach `nvarchar(850)` **losslessly** and preserve Greek URLs (see §1).

> **Want the plain-English version of what happens to long URLs when data is imported** (which links get shortened, and how)? See **[How URLs are shortened](How%20URLs%20Are%20Shortened)**.

---

## 1. What the upgrade actually does

EF migrations against the `urls` table. **Which ones run depends on the build you're upgrading from:**

1. **`202606011710001_ShrinkUrlsFullUrlColumn`** — does the real work: converts `full_url` to `nvarchar(850)` and creates the supporting non-clustered index `IX_urls_full_url`. It is idempotent and converts from any earlier shape (`(n)varchar(max)` or the superseded `varchar(1700)`). This is the migration that runs when you upgrade from a build whose `full_url` is still `(n)varchar(max)`.
2. **`202606011739254_UrlFullUrlVarcharMapping`** — `Up`/`Down` are empty (superseded — it was the snapshot refresh for the old `varchar(1700)` form). Runs in milliseconds; ignore it for capacity planning.
3. **`202606141000001_UrlFullUrlNvarchar`** — replays the idempotent converter and refreshes the EF Code-First model snapshot to `nvarchar(850)` (so the `Url.FullUrl` mapping doesn't trigger `AutomaticDataLossException` at every `AnalyticsEntitiesContext` construction). **For databases already on the earlier `varchar(1700)` build this is the migration that performs the `varchar(1700) → nvarchar(850)` conversion**; for everyone else it's a millisecond no-op.

**Two supported upgrade-from states, both lossless — Greek/Unicode URLs are preserved:**

- **From a pre-shrink build** (`full_url` = `(n)varchar(max)`): `ShrinkUrlsFullUrlColumn` widens straight to `nvarchar(850)`. A pure Unicode-preserving change.
- **From the `varchar(1700)` build**: `UrlFullUrlNvarchar` converts retained values to Unicode after the same length preflight. It does **not** recover characters already lost by an older import, and values longer than 850 characters still require review rather than silent truncation.

`urls.full_url` is the join / de-duplication key for every staging-table merge in the importers (`Migrate Hits Import into Hits.sql`, `Insert Activity from Staging Table.sql`, the Copilot SharePoint variant, and the App Insights clicks variant). As an `(n)varchar(max)` LOB column it **cannot be a B-tree index key**, so every one of those joins is forced into a full scan of the (largest dimension) `urls` table with LOB string comparisons. 1700 bytes is the SQL Server single-column non-clustered index-key limit, and the column must be `nvarchar` (not `varchar`) so it can hold any Unicode URL (e.g. Greek) without corruption — `nvarchar` is 2 bytes/char, so `nvarchar(850)` (= 1700 bytes) is the widest indexable Unicode URL column.

### In plain English, here's what happens step-by-step

For each step the actual time depends on how many rows are in `urls`.

1. **Skip-if-already-done check.** If the column is already `nvarchar(850)` *and* `IX_urls_full_url` already exists, the migration writes a one-line message and exits in milliseconds. Safe to re-run.

2. **Pre-flight data check.** The migration scans `urls` once **before changing anything** for **too-long URLs** — rows where `LEN(full_url) > 850`, which wouldn't fit the new column and would otherwise be truncated. **There is no longer any "lossy conversion" check:** the target is `nvarchar`, which represents every Unicode character, so Greek (and any other script) converts faithfully. The representability abort that blocked Greek customers on the old `varchar` build is gone.

   If the scan finds rows, the migration **lists up to 50 of them (`id` + `full_url`), prints the exact diagnostic query, and aborts without changing anything**. See *"If the migration aborts"* below.

3. **Convert the column.** `ALTER COLUMN full_url nvarchar(850) NOT NULL`. This is a *size-of-data* rewrite: SQL Server has to read every URL and re-store it inline in the clustered index leaf pages. It holds a schema-modification lock on `urls` for its full duration. **This is the dominant cost.**

4. **Build the index.** `CREATE NONCLUSTERED INDEX IX_urls_full_url ON urls(full_url)`. On Enterprise / Azure SQL DB / Azure SQL MI this is built `ONLINE = ON`, meaning normal reads and writes continue while it's building. On Standard / Web / Express / Developer SQL Server editions it's built **offline** (writes wait).

All steps stream live progress + per-step timing via `RAISERROR ... WITH NOWAIT` — watch them in the SSMS / Azure Data Studio *Messages* tab or in the SQL session running the migration.

### What you end up with

| Before | After |
|---|---|
| `urls.full_url` is `nvarchar(MAX)` (LOB column, can't be an index key) | `urls.full_url` is `nvarchar(850)` NOT NULL (Unicode-safe) |
| No supporting index on `full_url` | `IX_urls_full_url` (non-clustered) |
| Every staging-merge full-scans `urls` with LOB comparisons | Staging merges seek `IX_urls_full_url` |
| EF emits parameters that don't match the column → implicit conversion would defeat the index | `Url.FullUrl` is mapped as `nvarchar(850)` → seeks the index |

### What it does NOT do

- **It does not delete any rows.** If pre-flight finds offending rows it **aborts the whole migration** — the operator fixes the data and re-runs. It will never silently truncate or corrupt URLs. A later migration does delete rows: Stable 1830's `UniqueUrlsFullUrlIndex` removes duplicate `urls` rows, repointing their references, and rebuilds `IX_urls_full_url` as a unique index. An upgrade from before 1626 to a current build runs it in the same installer run, and it isn't safe with the importers running: see [Migrations that need a maintenance window](Updating%20the%20solution#migrations-that-need-a-maintenance-window).
- **It does not touch `hits`, `event_meta_sharepoint`, or any other table** that references `urls(id)` via `url_id`. Foreign-key references continue to point at the same `urls.id` rows.
- **It is not reversible without losing the index.** A `Down` migration is provided (drops the index, widens the column back to `nvarchar(MAX)`), but there is no data to undo because nothing about row identity was changed.

---

## 9. Quick reference summary

- **What changes:** `urls.full_url` becomes `nvarchar(850) NOT NULL` (Unicode-safe — preserves Greek and any non-Latin URLs) and gets a new non-clustered index `IX_urls_full_url`. These migrations delete no rows; Stable 1830's `UniqueUrlsFullUrlIndex`, which an upgrade to a current build also runs, then removes duplicate URL rows.
- **Companion migrations:** `UrlFullUrlVarcharMapping` (empty, superseded) and `UrlFullUrlNvarchar` (refreshes the EF model snapshot to `nvarchar(850)`). Both are millisecond no-ops — **except** when upgrading from the old `varchar(1700)` build, where `UrlFullUrlNvarchar` performs the `varchar(1700) → nvarchar(850)` conversion.
- **Time:** ~37 µs per row when the table fits in memory; **significantly worse once it doesn't** on slow storage like Standard HDD. Azure SQL DB (all tiers use SSD) degrades much more gracefully.
- **Storage cost:** post-migration `urls` grows because URLs move from LOB pages into the clustered PK leaf pages **and** are stored as 2-byte `nvarchar`. Budget **~3.5–4× current `urls` size** in data-file headroom (the ~2.5× figure on the [sizing page](URL%20Shrink%20Upgrade%20Sizing#2-measured-baseline-performance) was measured on the old `varchar(1700)` form).
- **Worst-case time:** ~2 days for 500M rows on S3 (100 DTU), or longer on a Standard HDD VM. Scale up.
- **Best ROI tweak:**
    - **Azure SQL DB customers:** temporarily scale to **S7 or Premium (P2 / P4 / P6)** for the upgrade — the runtime drops several-fold.
    - **VM-hosted SQL customers:** if your data disk is Standard HDD or Standard SSD and you have 25M+ rows, **switch the data disk to Premium SSD** before the upgrade.
- **Before:** stop web jobs, disable Power BI refresh, free up data-file headroom, scale up, confirm backup, **check for URLs longer than 850 chars so the migration doesn't abort** (non-Latin / Greek URLs are fine — only length matters).
- **During:** watch the SQL session messages; safe to leave running for as long as it takes — the installer's EF migration command timeout is infinite, so it won't abort mid-rewrite.
- **After:** verify `full_url` is `nvarchar(850)`, `IX_urls_full_url` is present, row count is unchanged (or lower only by the duplicates 1830's migration removed), then scale back and re-enable jobs.

---

*Based on a controlled benchmark of `DatabaseUpgrader.CheckDbUpgraded` against a freshly seeded database with 10,000,000 `urls` rows (avg URL 152 chars) on an Azure VM with Standard HDD disks and SQL Server 2025 Standard Developer Edition (the offline-index case). The benchmark was measured on the superseded `varchar(1700)` form (total 6 min 6 sec, including a ~41 sec "lossy varchar" scan that no longer runs). The `nvarchar(850)` operation is the same shape, with somewhat larger storage / log because nvarchar is 2 bytes/char.*

---

[Return to Updating the solution](Updating%20the%20solution) · [All topics in this guide](Updating%20the%20solution#guide-topics)

[Previous: Upgrade from Redis](Upgrade%20from%20Redis) · [Next: URL Shrink Upgrade Sizing](URL%20Shrink%20Upgrade%20Sizing)
