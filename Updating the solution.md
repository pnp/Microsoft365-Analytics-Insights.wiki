Occasionally it’s necessary to update the solution to a new version; either to resolve an issue or to take advantage of new capabilities.

The new version can either be a stable build or a testing build if you need a fix more urgently.

## Installer Upgrade Method

For stable builds, just follow the installation instructions again making sure that the "latest stable" release option is selected in the sources tab:

![Graphical user interface, text, application Description automatically generated](media/updating-the-solution-installer-upgrade-method.png)

For testing/dev builds you need to download each component manually from the releases website, and then in the installer specify each file location:

![Graphical user interface, text, application Description automatically generated](media/updating-the-solution-installer-upgrade-method-2.png)

Make sure you don’t mismatch each file.

Start the installation as before from the same configuration file + the above settings. The process will be as before:

1. Create Azure resources where necessary (if this is an upgrade, it shouldn’t need to create anything new).
2. Update the import web-jobs with the configured versions above.
3. Upgrade the SQL schema with any new changes.
    1. Most new versions don’t introduce schema changes, but some do.
4. Save the configuration applied in the SQL database & enter SharePoint URLs installed to, to the "org_urls" table so activity imports work there too.
5. Restart the app service.

The output should look something like this:

![Text Description automatically generated](media/updating-the-solution-installer-upgrade-method-3.png)

**Important**: once done, verify the web-jobs are running as per the [Verify](Verify#verify-import-jobs-are-running) page. If a database schema change has been applied or is required, then you should double-check the new binaries are running correctly.

## Portal permissions (when upgrading to Stable build 1846 or later)

From build 1846 the web portal enforces two Entra ID app roles: `Portal.Administration` for the Administration area, and `Portal.SeePII` for data about individual people. Nobody holds them until you assign them, so after an upgrade without them, signed-in users see only aggregate insights and the Administration area disappears — including for whoever ran the installer.

1. **Before upgrading**, create both roles on the runtime app registration and assign them. See [Portal permissions](Portal%20Permissions).
2. If that can't be done in time, set the web app's `EnforcePortalRoles` app setting to `false` for the changeover, and remove it once the roles are assigned. See [Portal permissions → Switching enforcement off temporarily](Portal%20Permissions#switching-enforcement-off-temporarily).
3. If you use Teams deep analytics, **authorise each Team again** after upgrading: see [Upgrading from a release that used Redis](#upgrading-from-a-release-that-used-redis).

## Upgrading from a release that used Redis

From Stable build 1846, the solution no longer uses Azure Cache for Redis / Azure Managed Redis. Runtime state lives in the solution storage account, in the `AnalyticsState` Azure Table. If you are upgrading from a release that used Redis, its contents are **not migrated**: plan for the following one-off effects.

### What changes immediately

- The installer no longer creates a cache, cache access policy, firewall rule, private endpoint or `privatelink.redis.*` private DNS zone, and no longer grants **Redis Cache Contributor**. Saved installer configuration schema moves from **2.6.0** to **3.0.0**. Older files still load; `RedisName` and `NetworkConfig.CustomEndpointNames.Redis` are ignored. The next time the installer saves the file, they are dropped and the file is stamped `"ConfigSchemaVersion": "3.0.0"`, as is the copy the installer records in the database. Re-open and re-save your configuration file after upgrading the installer.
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
