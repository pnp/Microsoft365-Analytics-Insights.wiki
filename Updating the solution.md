Occasionally it’s necessary to update the solution to a new version; either to resolve an issue or to take advantage of new capabilities.

The new version can either be a stable build or a testing build if you need a fix more urgently.

**On this page**

- [Stable build 1852 (upgrading from 1850)](#stable-build-1852-upgrading-from-1850)
- [Installer upgrade](#installer-upgrade-method)
- [Portal permissions](#portal-permissions-when-upgrading-to-stable-build-1846-or-later)
- [Older Redis-based deployments](#upgrading-from-a-release-that-used-redis)
- [Earlier, potentially expensive schema changes](#schema-change-considerations)

<a id="upcoming-framework-release-after-stable-build-1850"></a>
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

Start from a database stamped through **`202610021200001_LicenceHistory`**. If older migrations are still pending, read their separate operational notes first.

1. **`202610071200001_Agent365PackageCatalog`** — new empty catalog/import/element tables and their own indexes.
2. **`202610071400001_CopilotTurnPairing`** — nullable `copilot_chats.conversation_id` (no default; metadata-only) plus the empty `copilot_chat_duplicates` table and its own indexes.
3. **`202610080900001_AddPromptCategories`** — empty immutable taxonomy/classification tables.

For a DBA upgrade, use each exact matching **`<migration-id>.manual.sql`** file, in this order. Each validates/stamps with its **immediate predecessor**, copies the same EF model snapshot, and safely applies/stamps or no-ops on rerun. Do not edit `__MigrationHistory` by hand or skip a predecessor.

**Release downloads are available.** [Stable 1852](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1852) includes all three matching `.manual.sql` assets and all five component ZIPs. Use those assets together; a later testing build's files are not substitutes.

`Create DB.sql` is unchanged: these objects are **migration-owned**, not additions to that legacy bootstrap file. Do not recreate the database or rerun a create script over an existing installation.

The release-review fixes to settings timeouts, report availability, billing outcomes, catalog dates and counted-turn governance use the updated binaries/SQL extensions. They add **no fourth migration or app setting**: the chain above and installer schema **3.3.0** are the 1852 target. Stored echo DLP copies are repaired only when affected turns are revisited by import batches, not by a whole-history migration; see [turn counting and bounded repair](Copilot#how-a-copilot-studio-agents-turns-are-counted).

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
5. Apply the target schema upgrade, or the matching manual-script chain, before letting new importers run. The standard schema upgrade also refreshes reporting/maintenance SQL extensions; manual migration scripts alone do not replace that step.
6. Deploy the matching binaries/configuration. If ZIP extraction/deployment fails part-way, keep the maintenance window open and **rerun the same target build** after fixing the cause; a partial extraction is not success.
7. Verify the final migration stamp, portal sign-in/app roles and **Administration → Service configuration / Service health**. Re-enable the WebJobs and wait for a completed cycle. An informational **billing connection required** state is expected until a delegated administrator is connected; it is not evidence of zero consumption.
8. Re-enable report/profiling schedules after schema and imports are healthy. Check [known upgrade effects](Copilot#how-a-copilot-studio-agents-turns-are-counted): paired-turn counts and maker-testing exclusions can lower agent figures without adoption falling. Old credit estimates and discarded prompt text are not retroactively rebuilt.

## Installer Upgrade Method

For stable builds, just follow the installation instructions again making sure that the "latest stable" release option is selected in the sources tab:

![Graphical user interface, text, application Description automatically generated](media/updating-the-solution-installer-upgrade-method.png)

For testing/dev builds you need to download each component manually from the releases website, and then in the installer specify each file location:


Make sure every component comes from the **same build**. Back up first and pause the importers for the target release's maintenance window.

Start the installation as before from the same configuration file + the above settings. The process will be as before:

1. Download/extract the selected build and validate the target settings.
2. Create/update configured Azure resources where needed. An opted-in new service may create resources; an ordinary binaries-only upgrade does not imply provisioning everything.
3. Apply pending SQL migrations and extensions while importers cannot use a partial schema.
4. Deploy matching website/WebJob content and configuration; record the applied config and SharePoint URL scope.
5. Restart/verify the App Service and WebJobs. Website deployment has an intentional stop/start window; do not describe it as zero downtime.

The output should look something like this:


**Important**: once done, verify the web-jobs are running as per the [Verify](Verify#verify-import-jobs-are-running) page. If a database schema change has been applied or is required, then you should double-check the new binaries are running correctly.

## Portal permissions (when upgrading to Stable build 1846 or later)

From build 1846 the web portal enforces two Entra ID app roles: `Portal.Administration` for the Administration area, and `Portal.SeePII` for data about individual people. Nobody holds them until you assign them, so after an upgrade without them, signed-in users see only aggregate insights and the Administration area disappears — including for whoever ran the installer.

1. **Before upgrading**, create both roles on the runtime app registration and assign them. See [Portal permissions](Portal%20Permissions).
2. If that can't be done in time, set the web app's `EnforcePortalRoles` app setting to `false` for the changeover, and remove it once the roles are assigned. See [Portal permissions → Switching enforcement off temporarily](Portal%20Permissions#switching-enforcement-off-temporarily).
3. If you use Teams deep analytics, **authorise each Team again** after upgrading: see [Upgrading from a release that used Redis](#upgrading-from-a-release-that-used-redis).

## Upgrading from a release that used Redis

From Stable build 1846, the solution no longer uses Azure Cache for Redis / Azure Managed Redis. Runtime state lives in the solution storage account, in the `AnalyticsState` Azure Table. If you are upgrading from a release that used Redis, its contents are **not migrated**: plan for the following one-off effects.

### What changes immediately

- The installer no longer creates a cache, cache access policy, firewall rule, private endpoint or `privatelink.redis.*` private DNS zone, and no longer grants **Redis Cache Contributor**. That change introduced schema **3.0.0** from 2.6.0. Older files load; `RedisName` and `NetworkConfig.CustomEndpointNames.Redis` are ignored and dropped on re-save. The file/database copy is stamped with the **saving installer's current schema**—3.0.0 for 1850, **3.3.0 for 1852**.
- The installer UI no longer asks for a cache name or cache private-endpoint name. The web app and WebJobs no longer read a `Redis` connection string. Installer upgrades remove that connection string from App Service because the full connection-string collection is rewritten.
- The replacement state table is created automatically in the existing storage account named by the `Storage` connection string. If shared-key storage access is disabled, the runtime service principal must have **Storage Table Data Contributor** on the storage account. The installer already grants it; **Storage Blob Data Contributor** alone is not enough for tables.
- Private deployments use the storage account's `table` private endpoint and `privatelink.table.core.windows.net` DNS zone, which the installer has created since **Stable build 1716**. If your private deployment was last installed with an earlier build, running the current installer for this upgrade adds them. No other new resource, role or network rule is needed.

### One-off import effects

- **Teams deep analytics:** re-authorise every Team once in **Administration → Teams permissions**. The old per-Team delegated tokens were stored in Redis. Until re-authorised, those Teams' channel messages are not read; other Teams data continues importing.
- **Interval-gated imports:** the first cycle runs every gated import because the previous last-run stamps are gone. This includes user metadata, Teams metadata, Copilot usage reports, interaction history, Copilot Studio credits, Azure costs and usage reports.
- **Graph user import:** the first run performs a full read of all users because there is no delta checkpoint. This can take a few hours on a very large tenant; users are updated, not duplicated.
- **Usage reports and Teams channels:** each usage report downloads its full configured window once, and Teams channels are read in full once after re-authorisation.
- **Sent email import:** if enabled, each mailbox's Sent Items folder is read once more. Messages already imported are skipped, but the first pass is much slower than a normal delta run on large tenants.

### Clean up the old cache after the upgrade

The installer logs a warning for every `Microsoft.Cache/redis` or `Microsoft.Cache/redisEnterprise` resource it finds in the solution resource group, explaining that it is no longer used and can be deleted to stop paying for it. It never deletes resources automatically.

After confirming nothing else uses the cache:

1. Delete the Azure Cache for Redis / Azure Managed Redis resource.
2. On private deployments, delete the cache private endpoint and the `privatelink.redis.azure.net` / `privatelink.redis.cache.windows.net` private DNS zone if nothing else uses them.
3. Optionally remove the runtime service principal's now-unused **Redis Cache Contributor** role assignment from the resource group.

### Manual or binaries-only deployments

For deployments not upgraded by the installer, delete the `Redis` connection string from the App Service and keep the `Storage` connection string. If the storage account has shared-key access disabled, grant the runtime service principal **Storage Table Data Contributor** on the storage account before starting the new WebJobs.

On **private deployments**, also make sure the storage account has a `table` private endpoint (the installer names it `pe-<storage account>-table`) linked to the `privatelink.table.core.windows.net` private DNS zone, before starting the new WebJobs. Installers before **Stable build 1716** did not create them. A private deployment last installed with an older build, whose storage account blocks public network access, and upgraded with the binaries alone cannot reach its runtime state. (If the storage account still allows public network access, the state table is reached over its public endpoint and keeps working; creating the private endpoint is still recommended.) In the blocked case every state operation fails with `403 AuthorizationFailure`. The Graph user import is deferred on every cycle. Because it runs first, the Microsoft Graph imports after it (usage reports, Copilot usage reports, Teams, sent email, Copilot interaction history) are skipped too. The WebJob logs `Got exception on GetGraphTeamsAndUserData: User delta token store is unavailable and this process has no last committed checkpoint. Deferring user metadata/licence import rather than treating the outage as a cache miss and starting a full tenant crawl.` Teams deep analytics can't be authorised either. At the start of every audit-import cycle the WebJob also logs `Storage firewall/network rules rejected the Table checkpoint request (HTTP 403 AuthorizationFailure)`, which looks like a public-networking problem but here means the endpoint is missing. Run the current installer, or create the endpoint and DNS link by hand.

## Schema-change considerations

Most upgrades do not change the database schema. When they do, the installer will run any pending Entity Framework migrations during step 3 above. Some migrations can take significant time on large tenants — read the release notes for the version you are upgrading to before starting the maintenance window.

### Migrations that need a maintenance window

These are the recent migrations with a real operational cost. **"Stop the importer" means stop both analytics web jobs**, as in the checklist below.

| Migration | Impact | Stop the importer? |
|---|---|---|
| `UniqueUrlsFullUrlIndex` | De-duplicates `dbo.urls`: repoints references and deletes duplicate URL rows across separately committed batches, then rebuilds the URL index. `ONLINE` is attempted on Enterprise / Azure SQL DB / Azure SQL MI and falls back to an **offline, table-locking** build elsewhere. | **Yes — required.** The migration hard-fails if you skip it. It is not safe against concurrent writers: a row inserted mid-run can be cascade-deleted or left orphaned, which is data loss, not just re-introduced duplicates. |
| `ColumnstoreUsageReportMetrics` | Builds four indexes over the per-user daily usage-report tables. **Offline on every edition** — this migration does not attempt `ONLINE` — so each table is locked for the duration. The B-tree fallback indexes can add noticeable storage. | **Yes.** |
| `DenormaliseCopilotChatUserAndTime` | Adds and backfills `user_id` / `time_stamp` on `copilot_chats`, then indexes them. The migration's own benchmark records **about 15 s per million rows backfilled plus 6 s per million indexed**. Needs transaction-log headroom. | **Yes**, on editions where `ONLINE` index builds are unavailable. |
| `RetireImportDbHacks` | Normally a **millisecond metadata no-op**. It only does real work if the expected indexes are missing *or the wrong shape* — wrong uniqueness on `IX_PageRequestID` / `IX_ai_session_id`, or the wrong collation on `sessions.ai_session_id`. In that case it scans and de-duplicates `dbo.hits` and/or alters `dbo.sessions`, with an index build that is `ONLINE` only on Enterprise / Azure SQL DB / Azure SQL MI. The `hits` and `sessions` paths are independent. | Only in that exceptional fallback case. |
| `RetireUnusedAuditYammerStreamTables` | **Effectively instant.** The emptiness test is an `EXISTS`, and the drop path only ever runs against empty tables — no index build or table rewrite. | No. |
| `AgentCostTables`, `AgentCostUserCredits`, `DlpCopilotImpact` | Purely **additive** — new empty tables and their FK indexes. Nothing to rewrite. | No. |

Estimate from **your** table sizes before choosing the window: the index builds on the large fact tables (`audit_events`, `hits`, `copilot_chats` and the `*_user_activity_log` tables) are what decide its length. Each migration's XML doc comment carries its own measured figures.

### Audit Events FK upgrade (when upgrading past the release that introduced it)

The release that adds `AddAuditEventsOperationIndex` and `AddAuditEventsOperationFK` repairs a long-missing foreign key on `audit_events.operation_id`. On databases with more than ~50M audit events the FK validation step can take from minutes to hours depending on storage and SQL tier. **Before applying this upgrade on a large database**:

1. Stop the analytics web jobs.
2. Pause / unschedule Power BI dataset refreshes.
3. Consider scaling Azure SQL DB up temporarily for the duration of the upgrade.

See [Audit Events FK Upgrade](Audit%20Events%20FK%20Upgrade) for full timing estimates, the orphan-cleanup behaviour, and pre/post sanity-check scripts.
