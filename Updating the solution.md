<a id="guide-topics"></a>
**In this section:** [Upgrade to Stable 1856](Upgrade%20to%20the%20Next%20Release) · [Upgrade to Build 1852](Upgrade%20to%20Build%201852) · [Upgrade from Redis](Upgrade%20from%20Redis)

Occasionally it’s necessary to update the solution to a new version; either to resolve an issue or to take advantage of new capabilities.

The new version can either be a stable build or a testing build if you need a fix more urgently.

**On this page**

- [Stable build 1857](#stable-build-1857)
- [Stable build 1856](#stable-build-1856) ([detailed upgrade guide](Upgrade%20to%20the%20Next%20Release))
- [Stable build 1854](#stable-build-1854)
- [Stable build 1852 (upgrading from 1850)](Upgrade%20to%20Build%201852#stable-build-1852-upgrading-from-1850)
- [Upgrading across several releases](#upgrading-across-several-releases)
- [Manual (DBA) upgrade: the full script chain](#manual-dba-upgrade-the-full-script-chain)
- [Installer upgrade](#installer-upgrade-method)
- [Verify the upgrade](#verify-the-upgrade)
- [Backing up and restoring](#backing-up-and-restoring)
- [Portal permissions](#portal-permissions-when-upgrading-to-stable-build-1846-or-later)
- [Older Redis-based deployments](Upgrade%20from%20Redis#upgrading-from-a-release-that-used-redis)
- [Earlier, potentially expensive schema changes](#schema-change-considerations)

## Stable build 1857

[Stable 1857](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1857) is the **Latest** customer release, published on 30 October 2026 (release #790). It adds the [Copilot investment](Copilot%20Investment) and [Copilot spend](Copilot%20Spend) reports, an installer **Deployment → Prerequisites** report, resource-provider checks in **Test Configuration**, clearer credit-connection health, and cancellation of a running installation. The customer component ZIPs still run on **Windows / .NET Framework 4.8**.

| Starting point or concern | Required action |
|---|---|
| Already on 1856 | **No migrations, repair scripts or configuration-schema change**: saved installer JSON stays 3.5.0. Back up the database and the saved configuration, then run the new installer with **Update solution with latest release** |
| On 1854 or older | The 1857 installer applies 1856's four migrations as well, in the same run, so you don't have to deploy 1856 first. You do need 1856's preparation and its maintenance window, and the admin actions of every release you skip: see [Upgrading across several releases](#upgrading-across-several-releases) and the [Stable 1856 upgrade](Upgrade%20to%20the%20Next%20Release) |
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
| On 1852 or older | The installer applies every pending migration in one run. For a manual upgrade, run the earlier scripts first, in order: see [the full script chain](#manual-dba-upgrade-the-full-script-chain). 1854 added no migrations, so 1856's four follow `202610080900001_AddPromptCategories` |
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
| On 1850 or older | The installer applies every pending migration in one run; for a manual upgrade, run [the full script chain](#manual-dba-upgrade-the-full-script-chain) up to 1852's scripts. “No migrations from 1852” does not waive older work |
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

## Upgrading across several releases

**You don't need to install each release in between.** The installer's database upgrade applies every pending migration, in migration-ID order, in one run, so moving from 1846 to 1857 is one run of the 1857 installer and one maintenance window. Load your saved installer configuration in that installer and save it once; it is converted to the current schema (3.5.0) in one step.

What you can't skip is the **admin actions** of each release you pass. Work through the row of every release after the one you are on:

| Release | Migrations | Saved configuration | Admin actions |
|---|---|---|---|
| [1846](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1846) | 1, additive | 2.6.0 → 3.0.0 | **Before upgrading,** create and assign the two portal roles ([below](#portal-permissions-when-upgrading-to-stable-build-1846-or-later)). Redis is no longer used, so authorise each Team again if you use Teams deep analytics ([Upgrade from Redis](Upgrade%20from%20Redis)). `UserGroupsFilter` now applies to every per-user import |
| [1849](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1849) | 2, additive and instant | No change (3.0.0) | None required. The optional [Copilot audit backfill](Copilot%20Backfill) needs `AuditLogsQuery.Read.All` |
| [1850](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1850) | None | No change | **SharePoint page tracking only:** the installer removes the tracking extension's old tenant-wide registration. If you track pages but upgrade without the installer, or it logs that it couldn't check the app catalog, delete that entry by hand as the [1850 release notes](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1850) describe (§9) |
| [1852](Upgrade%20to%20Build%201852) | 3, additive | → 3.3.0 | Bypassing the report filter now needs both **Administration** and **See PII**. The optional billing connection needs the `/signin-agent-costs` [reply URL](Runtime%20App%20Reply%20URLs) |
| [1854](#stable-build-1854) | None | → 3.4.0 | Decide whether you want [health alerts](Installer-health-monitoring); configurations saved before 1854 stay opted out |
| [1856](Upgrade%20to%20the%20Next%20Release) | 4; one deletes duplicate rows | → 3.5.0 | **Before deploying,** decide on `CleanUpConcealedIdentityUsers`. **Afterwards,** rotate the runtime client secret, and delete dead-lettered call notifications and message-tracing captures from before the upgrade |
| [1857](#stable-build-1857) | None | No change (3.5.0) | A manual website deployment must include the generated `Web.config` |

For a manual (DBA) upgrade instead, run every pending script in order, each from the release it is attached to: see [the full script chain](#manual-dba-upgrade-the-full-script-chain) below.

> The cumulative upgrade is how the installer is designed to work, but not every combination of skipped releases has been tested. If you are several releases behind, rehearse the upgrade on a copy of your database first.

## Manual (DBA) upgrade: the full script chain

Each migration from `202607101200001` onwards has a `<migration-id>.manual.sql` script attached to the release that introduced it. A manual upgrade runs **every** pending script, in this order, each from its own release. This table covers 1846 to 1857:

| # | Script (`<migration-id>.manual.sql`) | Attached to release | Predecessor that must already be recorded | What it does |
|---|---|---|---|---|
| 1 | `202609221200001_UserOrganisations` | [1846](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1846) | `202609201430001_DropCopilotAdoptionPeriodTables` (1835) | Six empty `user_org_*` tables |
| 2 | `202610011330001_PortalGlobalFilter` | [1849](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1849) | #1 | `portal_global_filters` |
| 3 | `202610021200001_LicenceHistory` | 1849 | #2 | Three licence-history tables |
| 4 | `202610071200001_Agent365PackageCatalog` | [1852](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1852) | #3 | Agent 365 package catalog tables |
| 5 | `202610071400001_CopilotTurnPairing` | 1852 | #4 | `copilot_chats.conversation_id` and `copilot_chat_duplicates` |
| 6 | `202610080900001_AddPromptCategories` | 1852 | #5 | Prompt-category tables |
| 7 | `202610221500001_CopilotAgentNameAndFlagRecency` | [1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856) | #6 | Three columns on `copilot_agents` |
| 8 | `202610221500002_EventFileExtensionUnicode` | 1856 | #7 | `event_file_ext.extension_name` becomes `nvarchar` |
| 9 | `202610221500003_UniqueOnlineMeetingIds` | 1856 | #8 | **Deletes** duplicate `online_meetings` rows: back up first, and see [Migration 003](Upgrade%20to%20the%20Next%20Release#migration-003-duplicate-teams-meeting-rows-are-removed) |
| 10 | `202610230900001_AddCopilotCostPreview` | 1856 | #9 | Empty `copilot_cost_*` tables and their purge procedure |

1850, 1854 and 1857 attach no migration scripts. The standalone repair scripts attached to 1854 and 1856 (`repair_historical_copilot_evidence.sql`, `repair_split_copilot_agents.sql`) are optional and not part of this chain. Earlier releases attach the scripts for their own migrations; an older migration that has no script can only be applied by the installer.

To find where to start, look up the newest recorded migration and begin with the script after it:

```sql
SELECT TOP (1) MigrationId FROM dbo.__MigrationHistory ORDER BY MigrationId DESC;
```

Each script records itself in `__MigrationHistory` only if its predecessor is already recorded there; otherwise it stops with a severity-16 error. Some scripts check that before they change anything, and some only at that final step, so an error doesn't always mean nothing changed. The scripts are safe to re-run: fix the order and run them again. Don't edit `__MigrationHistory` by hand.

The scripts change the schema only. **Afterwards, refresh the SQL extensions** with the target build's installer: see [Forcing schema updates](SQL%20Upgrade%20Troubleshooting#forcing-schema-updates). Then [verify the upgrade](#verify-the-upgrade).

## Installer Upgrade Method

For a stable build, open the new release's installer, load your saved configuration and, in **Release & packages**, choose **Latest stable release on GitHub (download automatically)**:

![Released installer Release and packages workspace with synthetic upgrade settings](media/screenshots/installer-tab-sources.png)

For a testing build, download its ZIPs from the [releases page](https://github.com/pnp/Microsoft365-Analytics-Insights/releases), choose **Local downloads**, and browse to each file.

Make sure every component comes from the **same build**. Back up first and pause the importers for the target release's maintenance window.

In **Review & deploy**, keep **Upgrade SQL Database schema (if necessary)** and **Update solution with latest release** selected; both are on by default. Then deploy as before. The process will be:

1. Download/extract the selected build and validate the target settings.
2. Create/update configured Azure resources where needed. An opted-in new service may create resources; an ordinary binaries-only upgrade does not imply provisioning everything.
3. Apply pending SQL migrations and extensions while importers cannot use a partial schema.
4. Deploy matching website/WebJob content and configuration; record the applied config and SharePoint URL scope.
5. Restart/verify the App Service and WebJobs. Website deployment has an intentional stop/start window; do not describe it as zero downtime.

**Important**: once done, check the outcome with [Verify the upgrade](#verify-the-upgrade) below. If a database schema change has been applied or is required, then you should double-check the new binaries are running correctly.

## Verify the upgrade

Check all of these. The first three show that the database matches the build; only the last shows that the imports work again.

| Check | Where | Pass |
|---|---|---|
| The database upgrade finished | The installer log, or the **Output** pane of **File → Upgrade Database Schema** | It ends with `Database initialised successfully. Everything worked.` |
| The schema matches the build | Portal: **Administration → Service configuration → Imports and schema** | **Up to date with this build**. *The database is behind this build* means migrations are still pending: see [SQL upgrade troubleshooting](SQL%20Upgrade%20Troubleshooting#the-database-is-behind-this-build---run-the-upgrader) |
| The migrations are recorded | SQL, with the query below | The newest row is the last migration of the build you deployed: `202610230900001_AddCopilotCostPreview` for 1856 and 1857 |
| Both WebJobs are running | Azure portal: App Service → **WebJobs** | `Office365ActivityImporter` and `AppInsightsImporter` show **Running** |
| The imports work | Portal: **Administration → Service health → Import liveness** | The Office 365 activity importer completes a cycle after the upgrade. See [Verify](Verify) |

```sql
-- The newest recorded migrations
SELECT TOP (10) MigrationId FROM dbo.__MigrationHistory ORDER BY MigrationId DESC;
```

## Backing up and restoring

The solution keeps durable state in four places. Back them all up before an upgrade, and agree with your organisation how long backups are kept: they hold the same personal data as the live system.

| What | Where | What's in it | How to back it up |
|---|---|---|---|
| The analytics database | Azure SQL | Every imported fact, plus the settings kept in SQL (the report filter, user organisations), each applied installer configuration (`sys_configs`) and the migration history | Azure SQL's automatic backups support [point-in-time restore](https://learn.microsoft.com/en-us/azure/azure-sql/database/recovery-using-backups) within their retention period. Before an upgrade, also take a copy you control, such as a [database copy](https://learn.microsoft.com/en-us/azure/azure-sql/database/database-copy) |
| Runtime state | Storage account, `AnalyticsState` table | Import checkpoints, Teams deep-analytics refresh tokens, the billing connection, Copilot Adoption settings, investment assumptions, the DLP historical archive and more. See [Runtime state](Runtime%20State%20Reference) | Table storage has no point-in-time restore of its own, so export the table with a tool your organisation approves, such as Azure Storage Explorer. The export holds **credentials** and tenant data: protect it like a secret |
| Secrets | Key Vault | The runtime app's client secret (`appsecret`) and, if you use one, its certificate | Soft delete keeps deleted secrets for the vault's retention period. The runtime app registration is the real source, so you can always create a new secret and run the installer again |
| The installer configuration | The password-protected file you saved | Every installer setting, with secrets encrypted | Keep the file **and its password** in your secure store. Without them, every upgrade starts by re-entering all the settings |

Also record anything that isn't in those four: app settings you added to the App Service by hand (for example `CleanUpConcealedIdentityUsers` or `AzureCostScopes`), and the Entra ID side (both app registrations, their permissions and reply URLs, and who holds the portal roles).

**To restore:**

1. Stop both WebJobs.
2. Restore the database. A point-in-time restore creates a **new** database, so rename it to the original name, or point the solution's connection strings at it.
3. Deploy the packages of the build that matches the restored schema. After restoring a backup taken before an upgrade, that is the **older** build: don't run newer binaries against an older schema, or older importers against a newer one.
4. Restore `AnalyticsState` only if it was lost or damaged. After restoring the database to an earlier point, the checkpoints in Storage can be ahead of it, so the imports don't go back for the gap by themselves. Clear the checkpoints of the imports you need ([how](Runtime%20State%20Reference#forcing-a-re-import-or-retry-by-clearing-state)), bearing in mind that Microsoft's sources only go back so far: about seven days for the audit feed.
5. Start the WebJobs and run the checks in [Verify the upgrade](#verify-the-upgrade).

Rehearse a restore on a copy before you rely on it. Nothing here is a tested recovery-time or recovery-point promise.

## Portal permissions (when upgrading to Stable build 1846 or later)

From build 1846 the web portal enforces two Entra ID app roles: `Portal.Administration` for the Administration area, and `Portal.SeePII` for data about individual people. Nobody holds them until you assign them, so after an upgrade without them, signed-in users see only aggregate insights and the Administration area disappears — including for whoever ran the installer.

1. **Before upgrading**, create both roles on the runtime app registration and assign them. See [Portal permissions](Portal%20Permissions).
2. If that can't be done in time, set the web app's `EnforcePortalRoles` app setting to `false` for the changeover, and remove it once the roles are assigned. See [Portal permissions → Switching enforcement off temporarily](Portal%20Permission%20Verification#switching-enforcement-off-temporarily).
3. If you use Teams deep analytics, **authorise each Team again** after upgrading: see [Upgrading from a release that used Redis](Upgrade%20from%20Redis#upgrading-from-a-release-that-used-redis).

## Schema-change considerations

Most upgrades do not change the database schema. When they do, the installer will run any pending Entity Framework migrations during step 3 above. Some migrations can take significant time on large tenants — read the release notes for the version you are upgrading to before starting the maintenance window.

### Migrations that need a maintenance window

These are the recent migrations with a real operational cost, with the published stable release each first shipped in. Only the ones newer than the build you are on apply to you. **"Stop the importer" means stop both analytics web jobs.**

| Migration | Introduced in | Impact | Stop the importer? |
|---|---|---|---|
| `UniqueOnlineMeetingIds` | 1856 ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)) | De-duplicates `dbo.online_meetings`: repoints `copilot_event_meetings` onto one row per meeting and deletes the copies, in short separately committed batches, then narrows `meeting_id` to `nvarchar(850)` and builds a unique index. `ONLINE` is attempted on Enterprise / Azure SQL DB / Azure SQL MI, with an offline fallback; elsewhere the column change and index build are **offline and lock the table**. Disk-bound: about 12,000 copies a second on a quiet disk, as low as 45 to 64 a second on a heavily contended one. See [Migration 003](Upgrade%20to%20the%20Next%20Release#migration-003-how-long-it-takes-what-it-locks-and-the-space-it-needs). | **Yes.** The 1856 release notes require both importers stopped, and importers from an older build must not run against the database once it has finished. (The migration itself tolerates an importer that is left running.) |
| `DropCopilotAdoptionPeriodTables` | 1835 | **Deletes data, irreversibly.** Drops the seven tables that held Copilot Adoption's comparison over time: published periods, targets, digest sends, cohorts and interventions. Each drop logs how many rows it destroyed. The period, target and digest tables only ever filled on deployments that configured the Copilot Adoption digest email, but cohorts and interventions could be created on any deployment. The drops themselves are instant metadata operations. | No. But **back up first** if you used the digest, cohorts or interventions: rolling back recreates the tables empty. |
| `IndexPlatformUserActivityLogDate` | 1835 | Builds a covering index on `dbo.platform_user_activity_log`. Budget about 2 seconds and 30 MB per million rows. `ONLINE` on Azure SQL DB, Azure SQL MI and Enterprise/Developer; on Standard, Web, Express and LocalDB the table is locked while the index builds. | **Yes**, on editions without `ONLINE` index builds. |
| `IndexTeamsExplorerQueries` | 1833 | Builds four date indexes for the Teams Explorer, widening the existing `IX_date` on `teams_user_device_usage_log`. That table decides the window: roughly 3 to 4 seconds and 23 MB per million rows. `ONLINE` on Azure SQL DB, Azure SQL MI and Enterprise/Developer; on Standard, Web, Express and LocalDB each table is locked while its index builds. | **Yes**, on editions without `ONLINE` index builds. |
| `UniqueUrlsFullUrlIndex` | 1830 | De-duplicates `dbo.urls`: repoints references and deletes duplicate URL rows across separately committed batches, then rebuilds the URL index. `ONLINE` is attempted on Enterprise / Azure SQL DB / Azure SQL MI and falls back to an **offline, table-locking** build elsewhere. | **Yes — required.** The migration hard-fails if you skip it. It is not safe against concurrent writers: a row inserted mid-run can be cascade-deleted or left orphaned, which is data loss, not just re-introduced duplicates. |
| `ColumnstoreUsageReportMetrics` | 1810 | Builds four indexes over the per-user daily usage-report tables. **Offline on every edition** — this migration does not attempt `ONLINE` — so each table is locked for the duration. The B-tree fallback indexes can add noticeable storage. | **Yes.** |
| `DenormaliseCopilotChatUserAndTime` | 1810 | Adds and backfills `user_id` / `time_stamp` on `copilot_chats`, then indexes them. The migration's own benchmark records **about 15 s per million rows backfilled plus 6 s per million indexed**. Needs transaction-log headroom. | **Yes**, on editions where `ONLINE` index builds are unavailable. |
| `RetireImportDbHacks` | 1830 | Normally a **millisecond metadata no-op**. It only does real work if the expected indexes are missing *or the wrong shape* — wrong uniqueness on `IX_PageRequestID` / `IX_ai_session_id`, or the wrong collation on `sessions.ai_session_id`. In that case it scans and de-duplicates `dbo.hits` and/or alters `dbo.sessions`, with an index build that is `ONLINE` only on Enterprise / Azure SQL DB / Azure SQL MI. The `hits` and `sessions` paths are independent. | Only in that exceptional fallback case. |
| `RetireUnusedAuditYammerStreamTables` | 1830 | **Effectively instant.** The emptiness test is an `EXISTS`, and the drop path only ever runs against empty tables — no index build or table rewrite. | No. |
| `AgentCostTables`, `AgentCostUserCredits`, `DlpCopilotImpact` | 1830 | Purely **additive** — new empty tables and their FK indexes. Nothing to rewrite. | No. |

Estimate from **your** table sizes before choosing the window: the index builds on the large fact tables (`audit_events`, `hits`, `copilot_chats` and the `*_user_activity_log` tables) are what decide its length. Each migration's XML doc comment carries its own measured figures.

### Audit Events FK upgrade (when upgrading past the release that introduced it)

Stable 1604 added `AddAuditEventsOperationIndex` and `AddAuditEventsOperationFK`, which repair a long-missing foreign key on `audit_events.operation_id`. They only run when you upgrade from a build before 1604. On databases with more than ~50M audit events the FK validation step can take from minutes to hours depending on storage and SQL tier. **Before applying this upgrade on a large database**:

1. Stop the analytics web jobs.
2. Pause / unschedule Power BI dataset refreshes.
3. Consider scaling Azure SQL DB up temporarily for the duration of the upgrade.

See [Audit Events FK Upgrade](Audit%20Events%20FK%20Upgrade) for full timing estimates, the orphan-cleanup behaviour, and pre/post sanity-check scripts.
