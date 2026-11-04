[Updating the solution](Updating%20the%20solution) → **Upgrade to Build 1852**

> **Historical prerequisite guide.** Current Latest is **1857**. Keep the exact migration order below for databases older than 1852, then follow [Updating the solution](Updating%20the%20solution). 1852 → 1854 added no EF migrations; 1856 adds four after `202610080900001_AddPromptCategories` and saves installer schema 3.5.0; 1857 adds none. Do not downgrade to 1852 merely because this prerequisite page names its assets.

## Stable build 1852 (upgrading from 1850)

**Published 14 October 2026.** [Stable build 1852](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1852) contains these Framework changes, merged into code `main` at `f539794c`. Use the matching 1852 binaries and schema assets; do not substitute later `dev` or local changes.

| Upgrade question | What changes from 1850 |
|---|---|
| Runtime | Still **Windows / .NET Framework 4.8**. SDK-style project maintenance is not a .NET 10 migration |
| SQL | Three **purely additive** migrations below; existing tables/indexes are not rebuilt or backfilled by these migrations |
| Saved installer JSON | **3.0.0 → 3.1.0** adds the Agent 365 import toggle; **3.1.0 → 3.2.0** adds optional Foundry fields; **3.2.0 → 3.3.0** adds Azure OpenAI deployment type (older configs retain regional Standard). Old files load; re-saving with 1852 stamps **3.3.0** |
| Defaults | Agent 365 catalog import and Foundry provisioning are **off**. Provisioning a model does not enable prompt processing: a separate durable administrator opt-in is required |
| Permissions | Administration and See PII stay independent. Bypassing a global report filter now needs **both**; Administration alone no longer bypasses it |
| Optional services | [Agent 365](Agent%20365%20Package%20Catalog) needs its licence and `CopilotPackages.Read.All`; [prompt categories](Prompt%20Categories) need history consent, model access and durable opt-in; [billing consumption](Agent%20Costs%20Setup) needs a connected administrator |
| Downtime | Plan a quiet window. Standard upgrades stop the site around schema work; the standalone website-deployment script also uses ARM stop/start. Additive DDL is brief but a schema lock can wait on readers/writers |

### Exact migration and manual-script order

Start from a database stamped through **`202610021200001_LicenceHistory`**. If older migrations are still pending, run their scripts first, in order: see [the full script chain](Updating%20the%20solution#manual-dba-upgrade-the-full-script-chain).

1. **`202610071200001_Agent365PackageCatalog`** — new empty catalog/import/element tables and their own indexes.
2. **`202610071400001_CopilotTurnPairing`** — nullable `copilot_chats.conversation_id` (no default; metadata-only) plus the empty `copilot_chat_duplicates` table and its own indexes.
3. **`202610080900001_AddPromptCategories`** — empty immutable taxonomy/classification tables.

For a DBA upgrade, use each exact matching **`<migration-id>.manual.sql`** file, in this order. Each validates/stamps with its **immediate predecessor**, copies the same EF model snapshot, and safely applies/stamps or no-ops on rerun. Do not edit `__MigrationHistory` by hand or skip a predecessor.

**Release downloads are available.** [Stable 1852](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1852) includes all three matching `.manual.sql` assets and all five component ZIPs. Use those assets together; a later testing build's files are not substitutes.

`Create DB.sql` is unchanged: these objects are **migration-owned**, not additions to that legacy bootstrap file. Do not recreate the database or rerun a create script over an existing installation.

The release-review fixes to settings timeouts, report availability, billing outcomes, catalog dates and counted-turn governance use the updated binaries/SQL extensions. They add **no fourth migration or app setting**: the chain above and installer schema **3.3.0** are the 1852 target. Stored echo DLP copies are repaired only when affected turns are revisited by import batches, not by a whole-history migration; see [turn counting and bounded repair](Copilot%20Agent%20Evidence#how-a-copilot-studio-agents-turns-are-counted).

### Additive DDL timing, not whole-upgrade timing

Planning estimates for an otherwise healthy, quiet database, **excluding lock waits**, downloads, deployment and any separate data repair:

| Migration | 1M existing fact rows | 10M existing fact rows | 100M existing fact rows |
|---|---|---|---|
| Agent 365 catalog | About 1–5 seconds | About 1–5 seconds | About 1–5 seconds |
| Copilot turn pairing | About 1–5 seconds | About 1–5 seconds | About 1–5 seconds |
| Prompt categories | About 1–5 seconds | About 1–5 seconds | About 1–5 seconds |

These are **size-independent metadata/empty-table estimates**, not measured production promises. There is **no existing-table index build, backfill or rewrite** in these three migrations. The nullable column needs a brief schema-modification lock; a long transaction can make that wait much longer than the DDL itself. Pause importers and report refreshes rather than assuming the lock cannot block. Older pending migrations and upgrade SQL repairs have their own costs.

### Upgrade checklist

1. Record the current build, applied migration IDs, effective config and report/retention settings. Confirm a backup/restore plan, and retain any baseline workbooks you need.
2. Obtain **one matching build's** `ControlPanelApp.zip`, `Website.zip`, `Office365ActivityImporter.zip`, `AppInsightsImporter.zip` and, if used, `AITrackerInstaller.zip`. Do not mix stable/testing component versions.
3. Schedule a quiet window. Pause both continuous WebJobs and scheduled reporting/profiling activity; account for App Service stop/start. The standard installer needs the documented Azure management grants. If using `Deploy-AppServiceContent.ps1` for website content, supply its resource-group/subscription target and **ARM read/stop/start rights**—a publish profile alone is insufficient.
4. Load the existing configuration with the target installer, review defaults and optional Azure AI provisioning, and re-save it as schema **3.3.0** for 1852. Keep new services off unless their governance, licences, consent and cost/quota requirements are ready.
5. Apply the target schema upgrade, or the matching manual-script chain, before letting new importers run. The standard schema upgrade also refreshes reporting/maintenance SQL extensions; manual migration scripts alone do not replace that step, so after them run [Forcing schema updates](SQL%20Upgrade%20Troubleshooting#forcing-schema-updates).
6. Deploy the matching binaries/configuration. If ZIP extraction/deployment fails part-way, keep the maintenance window open and **rerun the same target build** after fixing the cause; a partial extraction is not success.
7. Verify the final migration stamp, portal sign-in/app roles and **Administration → Service configuration / Service health**, using [Verify the upgrade](Updating%20the%20solution#verify-the-upgrade). Re-enable the WebJobs and wait for a completed cycle. An informational **billing connection required** state is expected until a delegated administrator is connected; it is not evidence of zero consumption.
8. Re-enable report/profiling schedules after schema and imports are healthy. Check [known upgrade effects](Copilot%20Agent%20Evidence#how-a-copilot-studio-agents-turns-are-counted): paired-turn counts and maker-testing exclusions can lower agent figures without adoption falling. Old credit estimates and discarded prompt text are not retroactively rebuilt.

---

[Return to Updating the solution](Updating%20the%20solution) · [All topics in this guide](Updating%20the%20solution#guide-topics)

[Next: Upgrade from Redis](Upgrade%20from%20Redis)
