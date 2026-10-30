<a id="guide-topics"></a>
**In this section:** [Upgrade to Stable 1856](Upgrade%20to%20the%20Next%20Release) · [Upgrade to Build 1852](Upgrade%20to%20Build%201852) · [Upgrade from Redis](Upgrade%20from%20Redis)

Occasionally it’s necessary to update the solution to a new version; either to resolve an issue or to take advantage of new capabilities.

The new version can either be a stable build or a testing build if you need a fix more urgently.

**On this page**

- [Stable build 1857](#stable-build-1857)
- [Stable build 1856](#stable-build-1856) ([detailed upgrade guide](Upgrade%20to%20the%20Next%20Release))
- [Stable build 1854 (previous release)](#stable-build-1854)
- [Stable build 1852 (upgrading from 1850)](Upgrade%20to%20Build%201852#stable-build-1852-upgrading-from-1850)
- [Installer upgrade](#installer-upgrade-method)
- [Portal permissions](#portal-permissions-when-upgrading-to-stable-build-1846-or-later)
- [Older Redis-based deployments](Upgrade%20from%20Redis#upgrading-from-a-release-that-used-redis)
- [Earlier, potentially expensive schema changes](#schema-change-considerations)

## Stable build 1857

[Stable 1857](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1857) is the **Latest** customer release, published on 30 October 2026 (release #790). It adds the [Copilot investment](Copilot%20Investment) and [Copilot spend](Copilot%20Spend) reports, an installer **Deployment → Prerequisites** report, resource-provider checks in **Test Configuration**, clearer credit-connection health, and cancellation of a running installation. The customer component ZIPs still run on **Windows / .NET Framework 4.8**.

| Starting point or concern | Required action |
|---|---|
| Already on 1856 | **No migrations, repair scripts or configuration-schema change**: saved installer JSON stays 3.5.0. Back up the database and the saved configuration, then run the new installer with **Update solution with latest release** |
| On 1854 or older | Complete the [Stable 1856 upgrade](Upgrade%20to%20the%20Next%20Release) first. It has four migrations and needs a maintenance window |
| Before deploying | Review **Deployment → Prerequisites** in the new installer, then run **Test Configuration**. It now checks, read-only, that the Azure resource providers the deployment needs are registered. A provider confirmed as not registered stops the deployment before anything changes in Azure; a subscription administrator has to register it. The installer never registers providers itself |
| Packages | Update the website and both importer packages together. A manual deployment must include the website's generated `Web.config`, which now carries the query-string allowances for the new reports ([details](Manual%20Install%20Deploy%20Binaries)) |
| Downtime | No schema maintenance window from 1856. Replacing the packages, and the website and WebJob restarts that follow, still interrupt service briefly |
| Health alerts | On the first content upgrade from an older importer, the health rule can fire once while the new importer starts sending its cost-connection checks ([details](Health%20Alerts)) |
| Cancelling | Cancelling an installation isn't a rollback. If you cancel after the WebJobs were stopped, check and restart them, or run the update again |
| New reports | Optional: an administrator saves the [investment assumptions](Copilot%20Investment%20Assumptions) before the Copilot investment report shows money. Named people on both reports need **See PII** |

## Stable build 1856

[Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856) was published on 26 October 2026, and was the **Latest** customer release until [Stable 1857](#stable-build-1857) superseded it on 30 October 2026. It was built from code commit `4da2d3c5098dd352cc018d9028258884c20d800d` (release #782). It upgrades Stable 1854 and contains [PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768) (data-loss and reliability fixes in the web app and both importers), [PR #770](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/770) (the default-off [Copilot credit history preview](Experimental%20Copilot%20Credit%20Connection)) and [PR #784](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/784) (that preview's connections are managed with the existing **Portal.Administration** role). The customer component ZIPs still run on **Windows / .NET Framework 4.8**. [Upgrade to Stable 1856](Upgrade%20to%20the%20Next%20Release) is the detailed guide.

| Starting point or concern | Required action |
|---|---|
| Already on 1854 | **Four EF migrations**: `202610221500001_CopilotAgentNameAndFlagRecency`, `202610221500002_EventFileExtensionUnicode`, `202610221500003_UniqueOnlineMeetingIds` and `202610230900001_AddCopilotCostPreview`. `UniqueOnlineMeetingIds` deletes duplicate `online_meetings` rows, so **back up first** |
| On 1852 or older | Apply the [1852 migration chain](Upgrade%20to%20Build%201852#exact-migration-and-manual-script-order), plus any earlier pending prerequisites, first. 1854 added no migrations, so 1856's four follow `202610080900001_AddPromptCategories` |
| Downtime | Plan a **maintenance window with both importers stopped**. Deploy this build's matching website and importer packages **before** resuming the WebJobs |
| Manual (DBA) upgrade | Each migration's `<migration-id>.manual.sql` script is attached to the [release](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856). Run them **in migration-id order**, after `202610080900001_AddPromptCategories`; none records itself in `__MigrationHistory` unless its predecessor is recorded there |
| Saved installer configuration | Load the existing encrypted file in the new installer and re-save it: **3.4.0 → 3.5.0**, additive. The new `ImportTaskSettings.CopilotCostManagement` switch (Copilot credit history preview) defaults **off** |
| Before and after deploying | Decide whether to keep placeholder users from concealed usage reports (`CleanUpConcealedIdentityUsers`) before deploying, and **rotate the runtime client secret** afterwards. See [what changes](Upgrade%20to%20the%20Next%20Release#stable-build-1856-upgrading-from-1854) |

Follow the [Stable 1856 upgrade checklist](Upgrade%20to%20the%20Next%20Release#upgrade-checklist-for-stable-1856).

<a id="upcoming-framework-release-after-stable-build-1850"></a>
## Stable build 1854

[Stable 1854](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1854) was the previous **Latest** customer release, until [Stable 1856](#stable-build-1856) superseded it on 26 October 2026. Its code commit is `e00ff9ce239c30c75f39ab3f43323ac782f82c89` (release #767). Build 1853 was an obsolete draft and is not an upgrade target. The customer component ZIPs still run on **Windows / .NET Framework 4.8**; `net10.demo` is a PoC, not a substitute package.

| Starting point or concern | Required action |
|---|---|
| Already on 1852 | **No new EF migrations.** Deploy matching 1854 binaries and refresh the release's reporting/maintenance SQL extensions through the supported installer path |
| On 1850 or older | Apply the [1852 migration chain](Upgrade%20to%20Build%201852#exact-migration-and-manual-script-order), plus any earlier pending prerequisites; “no migrations from 1852” does not waive older work |
| Saved installer configuration | Load the existing encrypted file, review new fields and re-save: **3.3.0 → 3.4.0**. Old files remain compatible; legacy files without health-monitoring settings stay opted out |
| New operational controls | Review [health monitoring](Installer-health-monitoring), [Teams crawl budgeting](Importer%20Tuning%20Reference#teams-channel-work-budget-pending-release), and [guarded public-network return](Private%20Endpoints#returning-to-public-connectivity-pending-release) before applying them |
| Adoption settings | The [33-field editor](Copilot%20Adoption%20Settings) is shipped, not Unreleased. Existing values retain their defaults; seat-impact changes require confirmation |
| Wrong licence for one person | Use [licence diagnostics](User%20Licence%20Diagnostics) and its bounded queued refresh instead of clearing the tenant checkpoint by default |
| Historical Copilot evidence | Repair is **optional, not mandatory**. `repair_historical_copilot_evidence.sql` is a standalone repair asset, **not an EF migration** and not part of the migration prerequisite chain |
| Downtime | Plan a quiet maintenance window for content/configuration replacement and SQL-extension refresh; App Service stop/start is intentional. No zero-downtime claim |

### 1854 upgrade checklist

1. Record the installed build, effective settings, migration stamps and baseline reports privately. Confirm backup/restore access and stop both importers and dependent refresh schedules for the approved window.
2. Obtain all components from **1854**: `ControlPanelApp.zip`, `Website.zip`, `Office365ActivityImporter.zip`, `AppInsightsImporter.zip`, and `AITrackerInstaller.zip` when web tracking is used. Do not mix builds or use a removed draft.
3. In the released **left-tree installer workspace**, load the existing configuration. Review **Workloads**, **Accounts & permissions**, **Hosting & services**, **Azure AI**, **Database & storage**, **Networking**, and **Release & packages**. Re-save 3.4.0 privately. Provisioning a model still does not authorise prompt processing.
4. Review the exact target and selected steps under **Review & deploy**. **Deploy now** performs real writes. Apply missing historical migrations and current SQL extensions before resuming jobs; on an already-current 1852 database, do not invent a new migration or stamp repair SQL as one.
5. Verify deployed component versions, sign-in, independent Administration/See PII roles, global-filter enforcement, and the stored settings version. Resume jobs and check completed cycles, source freshness and Service health separately.
6. If monitoring was opted in, inspect the monitoring-step outcome, actual hosting-plan rule scopes and notification acceptance. Local fixtures or synthetic screenshots do not prove delivered alerts.
7. Re-enable schedules. Compare reports under the same period/population/settings; paired-turn corrections, retirement-window changes and repaired evidence can change figures without changed behaviour. A historical repair or Preview backfill needs its own approval, performance budget and acceptance record.

The released fixes include backfill recognition/recovery, bounded retained-evidence repair, settings governance, response/diagnostic integrity and per-person licence diagnostics. **Preview stays Preview**: open acceptance work (#144, #229, #425, #639, #682, #684, #686 and #699) must not be presented as proven live service or desktop behaviour.

## Installer Upgrade Method

For stable builds, follow the installation instructions again and select **Latest stable** under **Release & packages**:

![Released installer Release and packages workspace with synthetic upgrade settings](media/screenshots/installer-tab-sources.png)

For testing/dev builds you need to download each component manually from the releases website, and then in the installer specify each file location:


Make sure every component comes from the **same build**. Back up first and pause the importers for the target release's maintenance window.

Start the installation as before from the same configuration file + the above settings. The process will be as before:

1. Download/extract the selected build and validate the target settings.
2. Create/update configured Azure resources where needed. An opted-in new service may create resources; an ordinary binaries-only upgrade does not imply provisioning everything.
3. Apply pending SQL migrations and extensions while importers cannot use a partial schema.
4. Deploy matching website/WebJob content and configuration; record the applied config and SharePoint URL scope.
5. Restart/verify the App Service and WebJobs. Website deployment has an intentional stop/start window; do not describe it as zero downtime.

Use the operation centre to inspect the actual outcome; a synthetic example log is not a successful deployment.


**Important**: once done, verify the web-jobs are running as per the [Verify](Verify#verify-import-jobs-are-running) page. If a database schema change has been applied or is required, then you should double-check the new binaries are running correctly.

## Portal permissions (when upgrading to Stable build 1846 or later)

From build 1846 the web portal enforces two Entra ID app roles: `Portal.Administration` for the Administration area, and `Portal.SeePII` for data about individual people. Nobody holds them until you assign them, so after an upgrade without them, signed-in users see only aggregate insights and the Administration area disappears — including for whoever ran the installer.

1. **Before upgrading**, create both roles on the runtime app registration and assign them. See [Portal permissions](Portal%20Permissions).
2. If that can't be done in time, set the web app's `EnforcePortalRoles` app setting to `false` for the changeover, and remove it once the roles are assigned. See [Portal permissions → Switching enforcement off temporarily](Portal%20Permission%20Verification#switching-enforcement-off-temporarily).
3. If you use Teams deep analytics, **authorise each Team again** after upgrading: see [Upgrading from a release that used Redis](Upgrade%20from%20Redis#upgrading-from-a-release-that-used-redis).

## Schema-change considerations

Most upgrades do not change the database schema. When they do, the installer will run any pending Entity Framework migrations during step 3 above. Some migrations can take significant time on large tenants — read the release notes for the version you are upgrading to before starting the maintenance window.

### Migrations that need a maintenance window

These are the recent migrations with a real operational cost. **"Stop the importer" means stop both analytics web jobs**, as in the checklist below.

| Migration | Impact | Stop the importer? |
|---|---|---|
| `UniqueOnlineMeetingIds` (Stable 1856, [PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)) | De-duplicates `dbo.online_meetings`: repoints `copilot_event_meetings` onto one row per meeting and deletes the copies, in short separately committed batches, then narrows `meeting_id` to `nvarchar(850)` and builds a unique index. `ONLINE` is attempted on Enterprise / Azure SQL DB / Azure SQL MI, with an offline fallback; elsewhere the column change and index build are **offline and lock the table**. Disk-bound: about 12,000 copies a second on a quiet disk, as low as 45 to 64 a second on a heavily contended one. See [Migration 003](Upgrade%20to%20the%20Next%20Release#migration-003-how-long-it-takes-what-it-locks-and-the-space-it-needs). | **Yes.** The 1856 release notes require both importers stopped, and importers from an older build must not run against the database once it has finished. (The migration itself tolerates an importer that is left running.) |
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
