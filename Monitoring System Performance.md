This page covers how to monitor the **performance** of the analytics engine itself: how quickly imports complete, how to compare today's run against historical baselines, and how to keep the SQL database from slowing down as it grows.

If you are looking for general health alerting (DTU%, CPU, "no recent data" rules, etc.), see [Health Alerts](Health%20Alerts) instead, and [Monitoring](Monitoring) for the logs and events the importers write.

## 1. Why monitor performance?

Each web-job runs on a continuous loop and re-imports data from the Microsoft 365 audit/usage APIs into SQL. Two things tend to slow this loop down over time:

* **Volume of incoming data** - more users, more sites, more audit events per cycle.
* **Size of the SQL database** - merges, lookups and de-duplication queries get slower as tables grow.

If a single import cycle starts taking longer than 24 hours, the backlog from Microsoft 365 will grow faster than the importer can drain it and data will start being missed. The goal of this page is to catch that trend early.

## 2. Monitor how quickly imports are completing

### 2.1 How long each cycle takes: the `FinishedImportCycle` event

At the end of every import cycle, each importer sends a `FinishedImportCycle` custom event with the cycle's duration in its `ElapsedSeconds` measurement. This is the easiest signal to track. Run this in your App Insights / Log Analytics workspace to see a time series of the Microsoft 365 importer's cycle durations:

```kql
customEvents
| where name == "FinishedImportCycle" and operation_Name == "Office365ActivityImporter"
| extend MinutesTaken = todouble(customMeasurements.ElapsedSeconds) / 60
| project timestamp, MinutesTaken
| order by timestamp desc
```

Render it as a chart to spot the trend:

```kql
customEvents
| where name == "FinishedImportCycle" and operation_Name == "Office365ActivityImporter"
| extend MinutesTaken = todouble(customMeasurements.ElapsedSeconds) / 60
| summarize avg(MinutesTaken), max(MinutesTaken) by bin(timestamp, 1d)
| render timechart
```

Use `operation_Name == "AppInsightsImporter"` for the web-traffic importer. If `avg(MinutesTaken)` is creeping up week-on-week without a corresponding rise in tenant activity, that is the signal to investigate database performance (see section 4). The once-a-day usage reports run in the background, so they aren't part of the cycle's time; see [Monitoring](Monitoring#confirm-import-cycles--sections-are-finishing-custom-events) for each section's own events.

**The audit import on its own.** When an audit-based import (`ActivityLog`, `Copilot`, `ImportPowerPlatform` or `ImportDlp`) is on, `ProgramTasks.DownloadActivityData` also writes a trace at the end of the audit-log stage, with that stage's duration:

```text
Finished activity import. Time taken in = 12.43 minutes. Stats: ...
```

```kql
traces
| where operation_Name == "Office365ActivityImporter"
| where message startswith "Finished activity import"
| extend MinutesTaken = toreal(extract(@"Time taken in = ([0-9\.]+) minutes", 1, message))
| project timestamp, MinutesTaken, message
| order by timestamp desc
```

It times the audit import only, not the Graph imports, the costs or the usage reports, and a deployment with only Graph imports never writes it.

### 2.2 Cycle-to-cycle frequency

The default pause is **10 minutes**, or **20 at Gentle**, and `ImportCyclePauseMinutes` can override it. The gap between completion entries includes **work plus pause**, not just the pause:

```kql
customEvents
| where name == "FinishedImportCycle" and operation_Name == "Office365ActivityImporter"
| order by timestamp asc
| extend GapMinutes = datetime_diff('minute', timestamp, prev(timestamp))
| project timestamp, GapMinutes
```

### 2.3 Per-stage timings

When a cycle is slow, these show *which* step is the bottleneck.

**Every stage of a cycle.** From Stable 1856, each step of a cycle sends an `ImportStage` custom event when it ends, with its outcome and its duration in the `DurationMs` measurement. The Microsoft 365 importer's stages include the Graph import (`GraphMainPass`) and each of its sections, such as `Teams import`, the audit import (`ActivityImport`), `AgentCosts` and `CopilotCosts`, and the usage reports in the background (`GraphDeferredPass`); the web-traffic importer's is `AppInsightsImport`:

```kql
customEvents
| where name == "ImportStage" and timestamp > ago(7d)
| summarize Runs = count(), p95Minutes = percentile(todouble(customMeasurements.DurationMs), 95) / 60000
    by Job = operation_Name, Stage = tostring(customDimensions.Stage), Outcome = tostring(customDimensions.Outcome)
| order by p95Minutes desc
```

**Each day of web traffic.** The web-traffic importer sends an `AppInsightsDay` custom event for each day it reads, with the time spent downloading from Application Insights (`FetchSeconds`) and saving to SQL (`SaveSeconds`):

```kql
customEvents
| where name == "AppInsightsDay"
| extend Fetch = todouble(customMeasurements.FetchSeconds), Save = todouble(customMeasurements.SaveSeconds)
| summarize avg(Fetch), max(Fetch), avg(Save), max(Save) by bin(timestamp, 1d)
| render timechart
```

The same figures are in its trace, `AppInsightsDay: Day=<date>; Outcome=Saved; Mode=<mode>; Windows=<N>; PageViews=<N>; Events=<N>; FetchMs=<N>; SaveMs=<N>; ElapsedMs=<N>.` Two save steps also log their own time: `Hits batch imported and merged in <N>s.` and `Search merge completed in <N>s - <N> new rows.`

If `SaveSeconds`, or the time in `Hits batch imported and merged`, is what's growing, the database is the bottleneck. If `FetchSeconds` is the slow part, the Application Insights API is the bottleneck and the SQL cleanup below will not help.

### 2.4 HTTP time limits

On builds with the fix for [#846](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/846), each request the importers make directly to Microsoft Graph, the Management Activity API, Power Platform or Azure Cost Management has three time limits:

| Limit | Default | What happens |
|---|---|---|
| Time to start answering | 10 minutes | Tried again, at most twice |
| Longest gap with no data during a download | 5 minutes | Tried again, at most twice. A Microsoft 365 Copilot CSV that stalls part-way is discarded instead |
| Whole request, including retries, waits and the download | 60 minutes | The request fails |

A slow download that keeps arriving is not cut off until the 60 minutes are up. At the defaults, a service that never answers holds its import for about 30 minutes, and one that keeps answering late and then stalling for about 45. The limits are for one request, not for a whole import section or its SQL writes.

| Log text | Meaning |
|---|---|
| `HTTP attempt timed out calling … (limit=response-headers, 600s)` | The service had not started to answer in time |
| `HTTP attempt timed out calling … (limit=response-stall, 300s)` | The download started, then stopped arriving |
| `HTTP response timed out: no data arrived from … while reading the response body` | A Copilot CSV stalled. The incomplete report is not saved |
| `HTTP retry budget exhausted …` | The whole request reached 60 minutes |
| `Retryable HTTP 429` | The service asked the importer to slow down. This is throttling, not a timeout |

These lines name the type of endpoint, never the full URL. An audit download that times out is read again in the next cycle.

To change the first two limits, see [HTTP time limits](Importer%20Tuning%20Reference#http-time-limits).

## 3. Compare to previous metrics

### 3.1 Measure table size and row counts

Run this query against the analytics database to get a per-table breakdown of row count and disk space. The output is sorted largest-first so the tables eating the most space - and most likely to be slowing imports down - are at the top:

```sql
SELECT s.name AS SchemaName, t.name AS TableName,
       SUM(CASE WHEN p.index_id IN (0, 1) THEN p.row_count ELSE 0 END) AS [Rows],
       CAST(SUM(p.reserved_page_count) * 8.0 / 1024 AS decimal(18, 2)) AS ReservedMB
FROM sys.tables AS t
JOIN sys.schemas AS s ON s.schema_id = t.schema_id
JOIN sys.dm_db_partition_stats AS p ON p.object_id = t.object_id
WHERE t.is_ms_shipped = 0
GROUP BY s.name, t.name
ORDER BY ReservedMB DESC, SchemaName, TableName;
```

Run with the documented database administration access. Counts are metadata estimates: count heap/clustered rows once, while space includes every index. A permission refusal is not a zero-sized table.

Use this to answer two different questions:

* **"What needs attention right now?"** - The top of the list tells you exactly which table the [`Clean Old Data Data.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/main/src/Clean%20Old%20Data%20Data.sql) script (section 4) will benefit most.
* **"Am I importing data I don't need?"** - Disable the actual workload flag only after reviewing its reporting purpose. Disabling stops future collection; it **does not delete existing rows or reclaim space**. There are not separate current Entra/Exchange/General-audit checkboxes for every metadata table.

| If this table is huge ... | ... and you don't need that data, turn off |
|-|-|
| `hits`, `searches`, `sessions` | SharePoint web tracking (AITracker) |
| `event_meta_sharepoint` | `ActivityLog` / SharePoint audit; review `org_urls` scope |
| `audit_events`, other `event_meta_*` | Shared audit facts; review the enabled feed/workload flags, not a fictional per-table switch |
| `teams_channel_stats_log*`, tabs/membership | `GraphTeams` and explicit Team authorisation |
| Microsoft 365 `*_activity_log` tables | `GraphUsageReports` supplies the workload reports |
| `copilot_chats` / agent/resource facts | `Copilot`; retain enough history for the analysis you need |
| Copilot usage-report snapshots | `GraphCopilotUsageReports` |
| Prompt-history/classification facts | `CopilotInteractionHistory` plus independently governed enrichment settings |

Retired extended-properties/Teams add-on tables may be absent or retained read-only. Use the current [flag reference](Configuration%20Reference#what-to-import--importjobsettings) rather than trying to re-enable a retired import.

### 3.2 Track the trend over time

Keep approved private snapshots of table sizes and cycle durations, then compare trends. Growth helps decide whether to change retention, disable an unnecessary import or scale SQL; it is not itself permission to delete the history.

Check Query Store, CPU/data/log pressure and concurrent reports before concluding that deletion or an index rebuild will solve a slow cycle. See [Monitoring](Monitoring) for infrastructure symptoms.

## 4. Clean-up script for growing data

The maintenance script **permanently deletes** eligible old rows. It does **not archive** them elsewhere and is not a guaranteed performance repair. The installer does not schedule this retention script for you.

**Choose retention before running it.** The shipped cutoff is one month. That can erase usage-report/prompt evidence needed to recreate past reports or profiling weeks. The released 14-window agent-growth series needs **392 days of raw Copilot turns and billed-agent evidence**; an exported workbook is the point-in-time baseline preserved outside those raw facts.

**Script:** [`src/Clean Old Data Data.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/main/src/Clean%20Old%20Data%20Data.sql)

### 4.1 What it does

It applies a cutoff to the statements it contains; it is **not a complete “delete all analytics” operation**:

| Area | Tables affected |
|-|-|
| Web tracking | `hits`, whose `hits_clicked_elements` rows go with them (`ON DELETE CASCADE`), then orphaned rows in `searches` and `sessions`. **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #862](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/862)): `hits` in batches of 10,000 rows, like the Copilot loops below |
| Azure AD audit | `audit_event_azure_ad_props`, `event_meta_azure_ad` |
| Exchange audit | `audit_event_exchange_props`, `event_meta_exchange` |
| SharePoint audit | `event_meta_sharepoint` |
| General audit | `event_meta_general` |
| Teams | `teams_addons_log`, `teams_channel_stats_log`, `teams_channel_stats_log_keywords`, `teams_channel_stats_log_langs`, `teams_channel_tabs_log`, `team_membership_log` |
| Usage activity | `onedrive_usage_activity_log`, `onedrive_user_activity_log`, `outlook_user_activity_log`, `sharepoint_user_activity_log`, `teams_user_activity_log`, `yammer_device_activity_log`, `yammer_group_activity_log`, `yammer_user_activity_log` |
| Copilot usage reports | User-detail and tenant-count snapshots and their import logs, in bounded 10,000-row loops |
| Prompt history | Interactions, empty sessions, extracted keyword links/orphaned phrases and import logs; classifications are deleted before their interactions |
| Deliberately retained | Per-user watermarks/checkpoints, immutable taxonomy definitions, raw `copilot_chats` and Copilot Studio billing rows are not a general retention target of this script |

The dated audit deletes prune only the workload metadata listed above; they leave the parent `audit_events` records in place. The script also does not apply its cutoff to every per-person history, including Teams call feedback and licence-assignment history. This scope is unchanged: do not use this script to enforce a global data-age limit or to certify per-person erasure. Review the retained families separately under your approved policy, and use the [per-user purge](User%20Scope%20and%20Purge#purging-people-outside-the-scope) for identity-based removal.

The cut-off is set at the top of the script:

```sql
declare @archiveDateMax datetime
set @archiveDateMax = dateadd(month, -1, GETDATE())
```

Review/change the cutoff in your approved copy if needed. On self-hosted SQL, `GETDATE()` follows that server's clock; keep the intended UTC retention boundary consistent with imported timestamps. A changed cutoff cannot recreate rows already deleted.

### 4.2 Recommended way to run it

1. Confirm an approved retention policy, backup/restore plan and baseline exports. Inspect the **current script**, including guarded retired-table statements.
2. Validate against a restored or synthetic test database first, using pre/post date/count checks. A small rollback experiment is useful, but not a production-scale acceptance test.
3. Schedule a quiet window and pause both WebJobs plus overlapping report/profiling work.
4. Have the DBA review log/headroom and locking. **Do not wrap the entire large cleanup in one transaction just to preserve batching**: an outer transaction accumulates locks/log until commit or rollback and defeats the transaction-size benefit of the batched loops (the Copilot usage-report tables and, since 1860, `hits`: see below). The other statements are still single, larger deletes.
5. Run the approved copy in SSMS, inspect its messages and verify retained date ranges—not only rows removed.
6. Resume imports/reports and compare cycle/SQL measurements. Keep results private; do not post actual dataset counts or query payloads publicly.

**Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #862](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/862)): **old `hits` rows in batches.** Copies of the script from Stable 1859 and earlier delete old `hits` rows in one statement, which holds one long lock on `hits` and writes the whole purge to the log as one transaction. The [1860 copy](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/1860/src/Clean%20Old%20Data%20Data.sql) deletes them 10,000 at a time (`@hitsBatch`), until a batch deletes fewer than that. It deletes the same rows.

* **While it runs,** the script prints no progress of its own for `hits`. SSMS's **Messages** tab shows `(10000 rows affected)` for each batch, then a smaller count for the last one, or `(0 rows affected)` when the total was a whole number of batches. The session counts before and after the session clean-up follow, as before.
* **Stopping part-way.** Unless the script is wrapped in `begin transaction archive`, each batch is committed as it finishes. If you stop the script, the batches already done stay deleted, and only the one in progress is rolled back. To carry on, run the whole script again: it deletes only what is still older than its cutoff, which it works out again from `GETDATE()` on each run.

### 4.3 After the clean-up: reclaim space and refresh statistics

Deletion can free pages for reuse; it does not automatically shrink files or guarantee faster queries. Assess Query Store plans/waits, statistics and fragmentation, then use the configured **Database_Maintenance** runbook or a DBA-approved targeted maintenance plan.

Do not blindly rebuild every large table. A rebuild can need substantial log/tempdb/space and block writers, and the old example named retired tables that may no longer exist. Review [runbook schedules](Runbook%20Schedules) and the SQL edition/tier behavior for the actual operation.

**Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #862](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/862)): without the runbook, start from the index-maintenance script of 1860 or later, [`src/DB Maintenance.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/1860/src/DB%20Maintenance.sql). It is a repository script, not a release asset. **Copies of `src/DB Maintenance.sql` from Stable 1859 and earlier are a different, older script**: it rebuilds every index on every table offline with `FILLFACTOR = 80`, then runs `DBCC SHRINKDATABASE`. Don't run that one. The new script:

* **Changes nothing until you ask.** `@DryRun = 1` is the default: it lists each index it would maintain, with its size in pages, its fragmentation and the action it would take. Review that list first, then set `@DryRun = 0` to run it.
* **Maintains only fragmented indexes.** For each rowstore clustered or non-clustered index of at least `@MinPages` (1,000) pages: 5% to under 30% fragmented is reorganized, 30% or more is rebuilt, smallest first. Then it runs `sp_updatestats`. Heaps, columnstore, XML and spatial indexes are skipped, each index keeps its own fill factor, and it never shrinks the database.
* **Rebuilds ONLINE where the edition supports it:** Enterprise or Developer edition, Azure SQL Database and Azure SQL Managed Instance. An ONLINE rebuild still takes a short schema lock at its start and end. If one is refused, it rebuilds that index offline instead. On every other edition (Standard, Web, Express) a rebuild is offline and locks its table while it runs, so the importer and the reports wait for it.
* **Needs the WebJobs stopped** (App Service application setting `WEBJOBS_STOPPED = 1`) before you run it with `@DryRun = 0`; restore the setting afterwards. `@MaxMinutes` stops it starting another index operation after that many minutes: run it again to carry on, because indexes already done are no longer fragmented.
* **Refuses the wrong database.** It does nothing in a database without `dbo.__MigrationHistory`. An index that fails is reported and the run carries on; it ends with an error if anything failed.

If the profiling extension's `Database_Maintenance` runbook is deployed, it already maintains every index and statistic each week with `dbo.IndexOptimize`, at the same 5% and 30% thresholds: you don't need both. Indexes the older script rebuilt keep fill factor 80, so they are about a quarter larger than they need to be; the new script leaves that alone. To return one to the default, rebuild it once with `FILLFACTOR = 100`.

> On Azure SQL Database `DBCC SHRINKDATABASE` is generally **not** recommended - it increases fragmentation, and the file grows back at the next import. Rely on targeted index maintenance and autogrowth headroom instead.

### 4.4 Schedule it

Once you have run the script manually a couple of times and are confident in the retention window you want, schedule it. Options:

* Azure SQL **Elastic Jobs**, or **SQL Agent** on SQL Server/Managed Instance. Azure SQL Database does not gain SQL Agent by choosing a higher DTU tier.
* A small **Azure Automation runbook** invoking `Invoke-Sqlcmd` against the database.
* A **scheduled Azure Function** with a timer trigger.

Running it weekly is usually enough; running it more often than the importer cycle gains nothing.

### 4.5 Other clean-up scripts in the repo

For the rarer one-off cases, the repo also ships:

* [`Clean.Data.By.User.StoredProc.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1859/Clean.Data.By.User.StoredProc.sql), attached to [Stable 1859](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1859) (`src/Clean Data By User StoredProc.sql` in the repo) - creates `dbo.CleanDataByUser`, which deletes and anonymises what is stored about one person, as the portal's [User scope purge](User%20Scope%20and%20Purge#purging-people-outside-the-scope) does (e.g. for GDPR / right-to-be-forgotten requests). If you installed an older copy, run this one again after upgrading. Not a performance tool.

## 5. Quick checklist

| Symptom | First check | Action |
|-|-|-|
| Import cycle taking longer over time | KQL `FinishedImportCycle` trend (2.1) | Run table-size query (3.1); run [Clean Old Data Data.sql](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/main/src/Clean%20Old%20Data%20Data.sql) (4) |
| `SaveSeconds` / `Hits batch ... merged` slow | Per-stage timings / Query Store (2.3) | Investigate database waits/plans; retention or targeted maintenance only after evidence |
| `FetchSeconds` slow | Per-stage timings (2.3) | Not a DB issue - check Application Insights API throttling |
| App Service CPU spiking to 100% during imports | Azure Portal App Service metrics | Ease up the importers via [`ImportAggressiveness`](Importer%20Tuning%20Reference#reducing-importer-cpu-usage-aggressiveness) (set `Gentle`) and/or scale the plan up |
| DTU% pinned at 100% | Azure Portal SQL metrics and concurrent workload | Tune contention/query load and size SQL appropriately; see [Monitoring](Monitoring) |
| Cycle interval > 24h | KQL gap query (2.2) | Cleanup + upscale - data loss risk |
