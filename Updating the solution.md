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
3. If you use Teams deep analytics, **authorise each Team again** after upgrading: authorisations were kept in Redis, which build 1846 no longer uses, and were not carried over.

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
