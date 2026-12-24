<a id="guide-topics"></a>
**In this section:** [Upgrade to Build 1856](Upgrade%20to%20Build%201856) · [Upgrade to Build 1852](Upgrade%20to%20Build%201852) · [Upgrading from an older build](#upgrading-from-an-older-build): [Upgrade from Redis](Upgrade%20from%20Redis) · [URLs full URL shrink upgrade](URLs%20Full%20URL%20Shrink%20Upgrade) · [Audit events FK upgrade](Audit%20Events%20FK%20Upgrade)

This page is for administrators who run Microsoft 365 Advanced Analytics and want to move it to a newer build, to get a fix or to use new capabilities. It applies to every release. It explains how to upgrade with the installer or by hand, how to skip several releases in one upgrade, how much downtime to plan, and how to check that the upgrade worked. A release that needs more than these steps has its own page: see [Release-specific upgrade pages](#release-specific-upgrade-pages).

> **Stable 1875 was withdrawn on 24 December 2026. The latest release is [1871](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1871).**
>
> - **Why:** its last database step, `202612221200001_WidenCopilotInteractionIds`, can stop with SQL error 229 (`SELECT` and `UPDATE` permission denied on `conversation_content.read_audit`) when the account that runs it is a member of `db_owner` but not `dbo`.
> - **If you downloaded 1875,** don't install it. Wait for the build that replaces it.
> - **If its upgrade stopped on your database,** leave the database as it is. Don't remove the `DENY` on the `conversation_content` schema, and don't disable the upgrade's triggers. Copilot interaction history can't be saved until the upgrade finishes, but the other imports and the website keep working.
> - **Links to 1875 downloads** don't work for now. Whatever this wiki describes as "since Stable 1875" arrives with the replacement build.

**On this page**

- [Before you start](#before-you-start)
- [Upgrading across several releases](#upgrading-across-several-releases)
- [Upgrade with the installer](#upgrade-with-the-installer)
- [Manual (DBA) upgrade: the full script chain](#manual-dba-upgrade-the-full-script-chain)
- [Plan the downtime](#plan-the-downtime)
- [Verify the upgrade](#verify-the-upgrade)
- [If the upgrade fails](#if-the-upgrade-fails)
- [Backing up and restoring](#backing-up-and-restoring)
- [Release-specific upgrade pages](#release-specific-upgrade-pages)

## Before you start

Choose the build to upgrade to. Normally that is the [latest stable release](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/latest); a testing build is for when you need a fix sooner. Each release's notes on GitHub say what changed and what to do when you upgrade.

Every upgrade replaces the website and both WebJobs, and some also change the database. This page uses these terms:

| Term | Meaning |
|---|---|
| Migration | A numbered change to the database schema, such as `202610221500003_UniqueOnlineMeetingIds`. Each build contains every migration up to its own, and the installer applies the ones your database doesn't have yet |
| `__MigrationHistory` | The table in which the database records each migration applied to it |
| Manual script | `<migration-id>.manual.sql`: one migration as a T-SQL script, attached to the GitHub release that introduced it, for a DBA who upgrades the database by hand |
| Predecessor | The migration just before another one. A manual script records itself in `__MigrationHistory` only if its predecessor is already recorded there |
| SQL extensions | The reporting and maintenance procedures `profiling.*`, `dbo.CommandExecute` and `dbo.IndexOptimize`. The installer re-installs them every time it upgrades the database, even when no migration is pending; the manual scripts don't |
| Saved configuration | The password-protected file in which the installer keeps your settings. When a release adds settings or changes how the file is encrypted, the file's schema version changes (3.6.0 from 1859, for example); the installer converts an older file when you load it and save it again. Older installers can't always read a converted file: see [1859](#stable-build-1859) |

Before every upgrade:

1. **Read what changes.** Find each release after yours in [Upgrading across several releases](#upgrading-across-several-releases), and do the admin actions that must come before you deploy.
2. **Back up**, and note the build you're on: rolling back needs its packages. See [Backing up and restoring](#backing-up-and-restoring).
3. **Plan the window.** It must be long enough for the slowest migration you cross. See [Plan the downtime](#plan-the-downtime).
4. **Use one build.** Every package must come from the build you're upgrading to: `ControlPanelApp.zip` (the installer), `Website.zip`, `Office365ActivityImporter.zip`, `AppInsightsImporter.zip`, and `AITrackerInstaller.zip` if you track SharePoint pages. Don't mix builds. **Since Stable 1859** ([PR #814](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/814)), the installer refuses to upgrade the database with an older release's packages; see [SQL upgrade troubleshooting](SQL%20Upgrade%20Troubleshooting#the-control-panel-app-downloaded-for-this-release-is-older-than-this-installer).

## Upgrading across several releases

**You don't need to install each release in between.** The installer's database upgrade applies every pending migration, in migration-ID order, in one run, so moving from 1846 to 1859 is one run of the 1859 installer and one maintenance window. Load your saved installer configuration in that installer and save it once; it is converted to the current schema (3.6.0) in one step, and older installers can then no longer read its secrets ([1859](#stable-build-1859)).

What you can't skip is the **admin actions** of each release you pass. Work through the row of every release after the one you are on:

| Release | Migrations | Saved configuration | Admin actions |
|---|---|---|---|
| [1846](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1846) | 1, additive | 2.6.0 → 3.0.0 | **Before upgrading,** create and assign the two portal roles ([below](#upgrading-from-before-1846-portal-roles)). Redis is no longer used, so authorise each Team again if you use Teams deep analytics ([Upgrade from Redis](Upgrade%20from%20Redis)). `UserGroupsFilter` now applies to every per-user import |
| [1849](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1849) | 2, additive and instant | No change (3.0.0) | None required. The optional [Copilot audit backfill](Copilot%20Backfill) needs `AuditLogsQuery.Read.All` |
| [1850](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1850) | None | No change | **SharePoint page tracking only:** the installer removes the tracking extension's old tenant-wide registration. If you track pages but upgrade without the installer, or it logs that it couldn't check the app catalog, delete that entry by hand as the [1850 release notes](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1850) describe (§9) |
| [1852](Upgrade%20to%20Build%201852) | 3, additive | → 3.3.0 | Bypassing the report filter now needs both **Administration** and **See PII**. The optional billing connection needs the `/signin-agent-costs` [reply URL](Runtime%20App%20Reply%20URLs) |
| <a id="stable-build-1854"></a><a id="upcoming-framework-release-after-stable-build-1850"></a>[1854](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1854) | None | → 3.4.0 | Decide whether you want [health alerts](Installer-health-monitoring); configurations saved before 1854 stay opted out. Optional: the standalone [historical Copilot evidence repair](Copilot%20Historical%20Evidence%20Repair), which is not a migration |
| <a id="stable-build-1856"></a>[1856](Upgrade%20to%20Build%201856) | 4; one deletes duplicate rows | → 3.5.0 | **Before deploying,** decide on `CleanUpConcealedIdentityUsers`. **Afterwards,** rotate the runtime client secret, and delete dead-lettered call notifications and message-tracing captures from before the upgrade |
| <a id="stable-build-1857"></a>[1857](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1857) | None | No change (3.5.0) | A manual website deployment must include the generated `Web.config` ([details](Manual%20Install%20Deploy%20Binaries)). On the first content upgrade from an older importer, the health rule can fire once while the new importer starts sending its cost-connection checks ([details](Health%20Alerts)). Optional: an administrator saves the [investment assumptions](Copilot%20Investment%20Assumptions) before the Copilot investment report shows money |
| <a id="stable-build-1859"></a>[1859](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1859) | None | → 3.6.0. Installers from 1857 and earlier can't read the secrets in a file 1859 has saved; the first save keeps a `<name>.v1-backup.json` copy they can read ([details](Installer%20Configuration%20Workspace#saved-secrets-and-older-installers-schema-360)) | **Before deploying,** back up the configuration file. The installer account needs `Microsoft.Web/sites/publish/Action` on the web app ([details](Prerequisites#installer-service-principal)), and scripts that change something through the portal API must send `X-Requested-With: XMLHttpRequest` ([details](Security%20Model#who-can-use-the-web-portal)). **Deploy** with **Update solution with latest release** selected. If you track SharePoint pages, sign in to SharePoint when asked: the installer's SharePoint step gives tracked sites AITracker 1.6.5 and [restores root-web tracking](Web%20Tracking%20Troubleshooting#pages-on-a-site-collections-root-web-arent-tracked). **Afterwards,** re-run [`Clean.Data.By.User.StoredProc.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1859/Clean.Data.By.User.StoredProc.sql) if your DBAs installed `CleanDataByUser` ([details](Security%20Model#copilot-prompt-content)); optionally, [repair older page load times](Web%20Tracking%20Troubleshooting#repairing-page-load-times-stored-by-older-builds) with [`Repair.Page.Load.Times.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1859/Repair.Page.Load.Times.sql); and remove the old resource-group role assignments the installer lists ([details](Runtime%20Permissions#azure-rbac-roles-data-plane)). Consider rotating the SQL administrator password and both app secrets, which builds before 1859 stored in `sys_configs` and showed in the Install log ([details](Security%20Model#after-upgrading-from-a-build-before-1859)). Keep `<name>.v1-backup.json` only while you might go back to an older installer: it holds the secrets under weaker encryption. **Whenever you rotate** the runtime app's client secret or certificate, reconnect [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection#connection-and-probe-operations) |
| <a id="stable-build-1860"></a>[1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860) | None | No change (3.6.0) | **Before deploying,** if the web app runs on more than one instance, check that ARR affinity is on ([why](Copilot%20Adoption%20Troubleshooting#loading-progress-and-retrying-a-failed-analysis)). **Deploy** with this release's installer, which verifies every package it downloads and refuses a release without `release-manifest.json` ([details](Deployment%20Guidance#if-the-installer-cant-download-the-release)). For a manual database upgrade, use 1860's corrected `202610230900001_AddCopilotCostPreview.manual.sql` ([below](#manual-dba-upgrade-the-full-script-chain)); if you ran 1856's copy by hand, [check that it recorded itself](Upgrade%20to%20Build%201856#if-you-ran-1856s-addcopilotcostpreview-script-by-hand). **Afterwards,** replace bookmarks to `/Account/SignOut` and `/Account/ConnectTeams`, which now return 404 ([details](Security%20Model#who-can-use-the-web-portal)). Tell report readers without See PII that a dash means withheld, not zero, and review who holds See PII ([details](Portal%20Permissions#small-groups-withheld-from-readers-without-see-pii)). Update scripts that read the Copilot Adoption Cowork readiness CSV by column position: it gains two columns. If you have used the App Insights importer's `-logApiResponses` switch, delete its old dump files |
| <a id="stable-build-1861"></a>[1861](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1861) | None | No change (3.6.0) | If you deliberately pause imports with `WEBJOBS_STOPPED`, review that setting after deployment. The first usage-report pass can re-download stored dates whose coverage is unverified. Review coverage notices before sharing estimates; a blank is not a zero. |
| <a id="stable-build-1866"></a>[1866](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1866) | None | No change (3.6.0) | **Before deploying,** register `Microsoft.Network` even for a public-only installation. **Afterwards,** reconnect the Copilot Studio billing administrator if prompted; keep an existing connection marked **Connected**. Review [the reporting changes](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1866) if you consume per-person Studio exports. |
| <a id="stable-build-1867"></a>[1867](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1867) | 2; the index builds need a maintenance window | → 3.7.0 | Use JSON rather than XML with the portal API. After a schema-only upgrade, check [runtime SQL access to conversation content](Copilot%20Conversation%20Content#runtime-sql-access). |
| <a id="stable-build-1871"></a>[1871](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1871) | 3; no table backfill or index build | → 3.8.0 | **Before deploying,** approve [changes to conversation access and auditing](Copilot%20Conversation%20Content#read-permissions-and-auditing). Keep role enforcement on unless access for every signed-in reader is intended. |
| <a id="stable-build-1875"></a>1875 (**withdrawn**, see the top of this page) | 11; one rebuilds the Copilot interaction tables offline and needs a maintenance window if you have millions of interactions | No change (3.8.0) | **Before deploying,** run the sizing script and plan the window ([64-bit Copilot interaction IDs](#64-bit-copilot-interaction-ids)). Tell report readers without See PII that more figures about small groups are hidden ([details](Portal%20Permissions#small-groups-withheld-from-readers-without-see-pii)). If you show the portal inside another site, plan for that to stop working. **Deploy** with this release's installer, and deploy every package: older web jobs and portals don't work with the upgraded database. **Afterwards,** if a DBA upgraded the database by hand and the App Service signs in to SQL with its managed identity, narrow its SQL rights ([SQL Entra access](SQL%20Entra%20Access)). Start any open conversation search again, and download the new Power BI templates if you use them |

For a manual (DBA) upgrade instead, run every pending script in order, each from the release it is attached to: see [the full script chain](#manual-dba-upgrade-the-full-script-chain) below.

> The cumulative upgrade is how the installer is designed to work, but not every combination of skipped releases has been tested. If you are several releases behind, rehearse the upgrade on a copy of your database first.

### Upgrading from before 1846: portal roles

<a id="portal-permissions-when-upgrading-to-stable-build-1846-or-later"></a>
Stable 1846 introduced `Portal.Administration` for the Administration area and `Portal.SeePII` for data about individual people. The installer doesn't grant them, even to the person running it. Stable 1867 added `Portal.ConversationContent` for approved readers of retained Copilot conversations.

1. **Before upgrading**, [create missing roles and assign only the access needed](Portal%20Permissions).
2. Check `EnforcePortalRoles` is absent or `true`. If an earlier upgrade left it `false`, [review what every signed-in user can see](Portal%20Permission%20Verification#switching-enforcement-off-temporarily) before deploying, especially if you keep conversations.
3. If you use Teams deep analytics, **authorise each Team again** after upgrading: see [Upgrading from a release that used Redis](Upgrade%20from%20Redis#upgrading-from-a-release-that-used-redis).

## Upgrade with the installer

<a id="installer-upgrade-method"></a><a id="1854-upgrade-checklist"></a>
This is the usual way to upgrade. The installer of the build you're upgrading to upgrades the database and deploys the new packages in one run.

1. **Open the new installer.** Run `AnalyticsInstaller.exe` from the new build's `ControlPanelApp.zip`, and load your saved configuration with **File → Open Configuration File**.
2. **Review the settings.** Go through each page of the installer's left-hand tree. Settings that a release adds get the defaults its release notes describe, so check them before you go on. Save the configuration: it is converted to the current schema.
3. **Choose the packages.** For a stable build, choose **Latest stable release on GitHub (download automatically)** in **Release & packages**:

   ![Released installer Release and packages workspace with synthetic upgrade settings](media/screenshots/installer-tab-sources.png)

   For a testing build, download its ZIPs from the [releases page](https://github.com/pnp/Microsoft365-Analytics-Insights/releases), choose **Local downloads**, and browse to each file.
4. **Check the prerequisites.** Review **Deployment → Prerequisites**, then run **Test Configuration**. From 1857 it also checks, read-only, that the Azure resource providers the deployment needs are registered. A provider confirmed as not registered stops the deployment before anything changes in Azure; a subscription administrator has to register it. The installer never registers providers itself.
5. **Deploy.** In **Review & deploy**, keep **Upgrade SQL Database schema (if necessary)** and **Update solution with latest release** selected; both are on by default. Check the target, then deploy.
6. **Verify**, using [Verify the upgrade](#verify-the-upgrade). Then re-enable any report refreshes you paused, and do the admin actions that come after deploying.

### What the installer does

1. Downloads and extracts the selected build, and validates the target settings.
2. Creates or updates the configured Azure resources where needed. An opted-in new service may create resources; an ordinary binaries-only upgrade does not imply provisioning everything.
3. From Stable 1856, it first pauses both WebJobs, by setting the App Service setting `WEBJOBS_STOPPED` to `1`, and stops the website. Then it applies every pending migration, in order, and re-installs the SQL extensions.
4. Starts the website and deploys the matching website and WebJob packages and their configuration. It records the applied configuration and the SharePoint URL scope.
5. Puts the WebJobs back as they were before the upgrade.

So the website is down while the database is upgraded, and the WebJobs stay paused until the new packages are in place. There is no zero-downtime upgrade.

**If the installer stops part-way, or you cancel it,** the WebJobs can stay paused. That is deliberate: the old build's importers mustn't run against the upgraded database. Cancelling isn't a rollback. Fix the cause and run the same build's installer again, and don't start the WebJobs by hand until the database and the matching packages are both deployed. The same applies if you upgrade only the database by clearing **Update solution with latest release**: the WebJobs stay paused until you run the installer again with it selected.

## Manual (DBA) upgrade: the full script chain

Use this path when a DBA has to apply the database changes, for example because change control doesn't let the installer alter the database. You still need the new build's installer afterwards, to refresh the SQL extensions.

1. In the Azure portal, open the App Service → **WebJobs** and stop `Office365ActivityImporter` and `AppInsightsImporter`. Back up the database.
2. Find where to start. Look up the newest recorded migration, and begin with the script after it in the table below:

   ```sql
   SELECT TOP (1) MigrationId FROM dbo.__MigrationHistory ORDER BY MigrationId DESC;
   ```

3. Run every pending script in the order of the table, each from the release it is attached to.
4. Refresh the SQL extensions, which the scripts don't change. In the new build's installer, use **File → Upgrade Database Schema** ([steps](SQL%20Upgrade%20Troubleshooting#forcing-schema-updates)): with every migration already recorded, it applies none and only re-installs the extensions. Or run the installer as in [Upgrade with the installer](#upgrade-with-the-installer), which does the same and deploys the packages too.
5. If the installer didn't deploy the new packages, deploy them yourself, as in [Deploy the binaries](Manual%20Install%20Deploy%20Binaries). Then start the WebJobs.
6. [Verify the upgrade](#verify-the-upgrade).

Each migration from `202607101200001` onwards (first shipped in 1716) has a `<migration-id>.manual.sql` script attached to the release that introduced it. A manual upgrade runs **every** pending script, in this order, each from its own release. This table covers 1846 to 1875:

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
| 9 | `202610221500003_UniqueOnlineMeetingIds` | 1856 | #8 | **Deletes** duplicate `online_meetings` rows: back up first, and see [Migration 003](Upgrade%20to%20Build%201856#migration-003-duplicate-teams-meeting-rows-are-removed) |
| 10 | `202610230900001_AddCopilotCostPreview` | [1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1860/202610230900001_AddCopilotCostPreview.manual.sql): the corrected copy, not 1856's ([why](#use-1860s-copy-of-10)) | #9 | Empty `copilot_cost_*` tables and their purge procedure |
| 11 | [`202612041400001_IndexAgentProfileLookups`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1867/202612041400001_IndexAgentProfileLookups.manual.sql) | 1867 | #10 | Three indexes for agent profile reads. Plan around the largest `copilot_chats` index. |
| <a id="12-addcopilotconversationcontent"></a>12 | [`202612041500001_AddCopilotConversationContent`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1867/202612041500001_AddCopilotConversationContent.manual.sql) | 1867 | #11 | Empty `conversation_content` schema and database roles. See [runtime SQL access](Copilot%20Conversation%20Content#runtime-sql-access). |
| 13 | [`202612141500001_AddConversationThreads`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1871/202612141500001_AddConversationThreads.manual.sql) | 1871 | #12 | Thread read procedures and nullable columns on the historical audit table. |
| 14 | [`202612161230001_SimplifyConversationReads`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1871/202612161230001_SimplifyConversationReads.manual.sql) | 1871 | #13 | Updates read procedures for app filtering and removes new product read-audit writes. |
| 15 | [`202612161500001_ExplainConversationAppMatches`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1871/202612161500001_ExplainConversationAppMatches.manual.sql) | 1871 | #14 | Adds matching-message previews and app labels to the read procedures. |
| 16 | [`202612180900001_AddTeamsScoredMessageCount`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612180900001_AddTeamsScoredMessageCount.manual.sql) | 1875 | #15 | One nullable column, so that Teams sentiment is averaged over scored messages only. |
| 17 | [`202612181000001_BoundConversationCaptureGapStatus`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612181000001_BoundConversationCaptureGapStatus.manual.sql) | 1875 | #16 | Replaces the procedure that reports gaps in conversation capture. No table change. |
| 18 | [`202612181430001_PinConversationThreadPages`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612181430001_PinConversationThreadPages.manual.sql) | 1875 | #17 | Nullable columns, a one-row version table and new read procedures, so that conversation pages stay consistent while data arrives. |
| 19 | [`202612181720001_RecordInstallLogOffset`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612181720001_RecordInstallLogOffset.manual.sql) | 1875 | #18 | One nullable column on `sys_configs`. Run it before you deploy the new portal or run the new installer's registration step. |
| 20 | [`202612181900001_IndexSentEmailRecipientAddresses`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612181900001_IndexSentEmailRecipientAddresses.manual.sql) | 1875 | #19 | One index on `sent_email_recipients`. Run it before anyone uses the updated User scope purge. See [Plan the downtime](#migrations-that-need-a-maintenance-window). |
| 21 | [`202612181930001_DeduplicateConversationKeywordPages`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612181930001_DeduplicateConversationKeywordPages.manual.sql) | 1875 | #20 | Replaces `conversation_content.list_threads`. No table change. |
| 22 | [`202612182125001_PreserveConversationKeywordCandidates`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612182125001_PreserveConversationKeywordCandidates.manual.sql) | 1875 | #21 | Replaces `conversation_content.list_threads`. No table change. |
| 23 | [`202612190910001_AddTeamsChannelReplayProtection`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612190910001_AddTeamsChannelReplayProtection.manual.sql) | 1875 | #22 | New empty tables that stop a Teams channel message being counted twice. Stop the old importer first. |
| 24 | [`202612190930001_MatchRenderedConversationWords`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612190930001_MatchRenderedConversationWords.manual.sql) | 1875 | #23 | Replaces `conversation_content.list_threads`. No table change. Restart any keyword search that was open. |
| 25 | [`202612190940001_CheckpointCopilotTurnRepair`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612190940001_CheckpointCopilotTurnRepair.manual.sql) | 1875 | #24 | A new empty checkpoint table for the importer's own Copilot repair. |
| 26 | [`202612221200001_WidenCopilotInteractionIds`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612221200001_WidenCopilotInteractionIds.manual.sql) | 1875 | #25 | Changes the ID of Copilot interactions from `int` to `bigint` and rebuilds those tables' indexes. Run it as `dbo` or a member of `db_owner`, outside a transaction, with both WebJobs and the website stopped. See [64-bit Copilot interaction IDs](#64-bit-copilot-interaction-ids). |

<a id="use-1860s-copy-of-10"></a>**#10: use the copy attached to 1860, not 1856's.** The copy of `202610230900001_AddCopilotCostPreview.manual.sql` attached to Stable 1856 could finish without recording itself: when #9 wasn't recorded, it reported an error, but sqlcmd and SSMS carried on to its next batch, created the tables and recorded nothing, and sqlcmd still exited with code 0. The [corrected copy attached to Stable 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1860/202610230900001_AddCopilotCostPreview.manual.sql) stops before changing anything until #9 is recorded. It isn't a new migration. If you ran 1856's copy by hand, [check that both are recorded](Upgrade%20to%20Build%201856#if-you-ran-1856s-addcopilotcostpreview-script-by-hand).

1850, 1854, 1857, 1859, 1861 and 1866 contain no new migrations, and 1860 attaches only that corrected copy of #10. Earlier releases, back to 1716, attach the scripts for their own migrations. An older migration has no script and can only be applied by the installer: that includes the large-table upgrades of 1604, 1626 and 1634 ([Upgrading from an older build](#upgrading-from-an-older-build)).

Four releases also attach standalone SQL scripts. None is a migration or part of this chain, and the installer runs none of them:

- `repair_historical_copilot_evidence.sql` (1854, with a [new version in 1875](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/repair_historical_copilot_evidence.sql)) is a bounded repair. The importer runs it itself every cycle, so you run it by hand only to speed it up: see [Copilot historical evidence repair](Copilot%20Historical%20Evidence%20Repair).
- `repair_split_copilot_agents.sql` (1856) is attached so that a DBA can inspect it. The importer runs the same repair itself every cycle, so normally there is nothing to do.
- [`Repair.Page.Load.Times.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1859/Repair.Page.Load.Times.sql) (1859) corrects the page load times that older builds stored ten times too small. It's optional: run it once, by hand, after upgrading. See [Repairing page load times stored by older builds](Web%20Tracking%20Troubleshooting#repairing-page-load-times-stored-by-older-builds).
- [`Clean.Data.By.User.StoredProc.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1859/Clean.Data.By.User.StoredProc.sql) (1859) creates the optional per-person erasure procedure `dbo.CleanDataByUser`. If your DBAs installed it, run the script again after upgrading: it's `CREATE OR ALTER`. See [Security model](Security%20Model#copilot-prompt-content).

GitHub replaces the spaces in attachment names with dots: in the repository, the 1859 scripts are `src/Repair Page Load Times.sql` and `src/Clean Data By User StoredProc.sql`.

Each script records itself in `__MigrationHistory` only if its predecessor is already recorded there; otherwise it stops with a severity-16 error. Some scripts check that before they change anything, and some only at that final step, so an error doesn't always mean nothing changed. The scripts are safe to re-run: fix the order and run them again. Don't edit `__MigrationHistory` by hand.

## Historical reporting limits after upgrading to 1859 or later

Stable 1859 corrected how the importers write the records below. Upgrading does not rewrite records already stored by earlier builds. The cutoff for a comparison is when the corrected importer started writing, not necessarily the timestamp of the underlying event: imports can pick up older events.

| Data | What can still be wrong in existing records | What to do |
| --- | --- | --- |
| SharePoint and OneDrive audit site attribution | Per-site totals can be too high for the root or a sibling site and too low for the site where an event took place. A retained item URL may identify a site collection but does not establish the subsite boundary. | Do not use old per-site totals as a precise baseline. There is no supported bulk reassignment; guessing from item URLs could move valid subsite records. |
| OneDrive file events under Audit.General | An event can have both its correct SharePoint metadata and a redundant general metadata row. Older data can inflate **Other general workload audit events** in User data lookup and make a Copilot Adoption window look as though the general feed was present. | Treat that historical coverage signal as unverified, not proof of a complete import. No cleanup ships for the redundant rows. Do not delete every OneDrive row from general metadata: events without SharePoint metadata may need that row. |
| Teams call feedback | The rating can be missing or linked to the wrong participant. Call ratings and User data lookup can be incomplete, and a per-user purge follows the stored link, not the feedback's original author. | Do not treat an old rating or purge count as proof of who left feedback. The original endpoint was not retained, so there is no supported reassignment or blanket purge by date. Raise historical erasure concerns with your data owner. |
| Teams channel statistics | Some replies by people outside the filter were included. A rejected delta token could also lead to previously counted messages and reactions being counted again, affecting historical conversation trends and sentiment. | Use readings written by the corrected importer for comparisons that need consistent counting. The stored aggregates cannot be recomputed from message text because the text was not retained. |

See [PR #819](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/819), [PR #826](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/826) and [PR #827](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/827) for the fixes. These four limitations are documented rather than repaired. The separate [page-load time repair](Web%20Tracking%20Troubleshooting#repairing-page-load-times-stored-by-older-builds) still applies where needed.

## Plan the downtime

<a id="schema-change-considerations"></a>
Every upgrade interrupts the service briefly: the installer stops the website while it upgrades the database, and the WebJobs restart on the new packages. For most upgrades, that is all the downtime there is. A few migrations rewrite or index large tables, and can take from minutes to hours on a large tenant. If your upgrade crosses one of them, plan a maintenance window: keep both importers stopped, and pause Power BI dataset refreshes and other reporting against the database. Read the release notes of every release you cross.

### Migrations that need a maintenance window

These are the migrations with a real operational cost, with the published stable release each first shipped in. Only the ones newer than the build you are on apply to you. **"Stop the importer" means stop both analytics web jobs.**

| Migration | Introduced in | Impact | Stop the importer? |
|---|---|---|---|
| `WidenCopilotInteractionIds` | 1875 ([PR #1126](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1126)) | Changes the IDs of Copilot interactions and of their keywords from `int` to `bigint`, so that a very large tenant can't run out of IDs. Every row, ID, index, key and permission is kept. The indexes of `copilot_interactions`, `copilot_interaction_keywords`, `copilot_prompt_classifications` and the `conversation_content` tables are rebuilt **offline on every edition**. Measured on Azure SQL with 1 million synthetic interactions (about 900 MB of tables and indexes): **15 to 17 minutes on S2, 2.5 minutes on P2**. With 10 million (about 9 GB): **3 hours on S2, 26 minutes on P2**, with about 1.3 GB more space in use at the peak. An empty or small database takes seconds. See [64-bit Copilot interaction IDs](#64-bit-copilot-interaction-ids). | **Yes, and the website.** The installer stops both. Until the upgrade finishes, writes to these tables are refused with error 51232. |
| `IndexSentEmailRecipientAddresses` | 1875 ([PR #1059](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1059)) | Builds one index on `dbo.sent_email_recipients`. It took about 1 to 2 seconds for 2 million recipient links on a local test server and added about 27 MB; a service tier with slow storage takes longer. `ONLINE` is attempted on Enterprise / Azure SQL DB / Azure SQL MI, with an offline fallback; elsewhere it is offline and blocks sent-email writes while it builds. | **Yes**, on editions without `ONLINE` index builds. |
| `UniqueOnlineMeetingIds` | 1856 ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)) | De-duplicates `dbo.online_meetings`: repoints `copilot_event_meetings` onto one row per meeting and deletes the copies, in short separately committed batches, then narrows `meeting_id` to `nvarchar(850)` and builds a unique index. `ONLINE` is attempted on Enterprise / Azure SQL DB / Azure SQL MI, with an offline fallback; elsewhere the column change and index build are **offline and lock the table**. Disk-bound: about 12,000 copies a second on a quiet disk, as low as 45 to 64 a second on a heavily contended one. See [Migration 003](Upgrade%20to%20Build%201856#migration-003-how-long-it-takes-what-it-locks-and-the-space-it-needs). | **Yes.** The 1856 release notes require both importers stopped, and importers from an older build must not run against the database once it has finished. (The migration itself tolerates an importer that is left running.) |
| `DropCopilotAdoptionPeriodTables` | 1835 | **Deletes data, irreversibly.** Drops the seven tables that held Copilot Adoption's comparison over time: published periods, targets, digest sends, cohorts and interventions. Each drop logs how many rows it destroyed. The period, target and digest tables only ever filled on deployments that configured the Copilot Adoption digest email, but cohorts and interventions could be created on any deployment. The drops themselves are instant metadata operations. | No. But **back up first** if you used the digest, cohorts or interventions: rolling back recreates the tables empty. |
| `IndexPlatformUserActivityLogDate` | 1835 | Builds a covering index on `dbo.platform_user_activity_log`. Budget about 2 seconds and 30 MB per million rows. `ONLINE` on Azure SQL DB, Azure SQL MI and Enterprise/Developer; on Standard, Web, Express and LocalDB the table is locked while the index builds. | **Yes**, on editions without `ONLINE` index builds. |
| `IndexTeamsExplorerQueries` | 1833 | Builds four date indexes for the Teams Explorer, widening the existing `IX_date` on `teams_user_device_usage_log`. That table decides the window: roughly 3 to 4 seconds and 23 MB per million rows. `ONLINE` on Azure SQL DB, Azure SQL MI and Enterprise/Developer; on Standard, Web, Express and LocalDB each table is locked while its index builds. | **Yes**, on editions without `ONLINE` index builds. |
| `UniqueUrlsFullUrlIndex` | 1830 | De-duplicates `dbo.urls`: repoints references and deletes duplicate URL rows across separately committed batches, then rebuilds the URL index. `ONLINE` is attempted on Enterprise / Azure SQL DB / Azure SQL MI and falls back to an **offline, table-locking** build elsewhere. | **Yes — required.** The migration hard-fails if you skip it. It is not safe against concurrent writers: a row inserted mid-run can be cascade-deleted or left orphaned, which is data loss, not just re-introduced duplicates. |
| `ColumnstoreUsageReportMetrics` | 1810 | Builds four indexes over the per-user daily usage-report tables. **Offline on every edition** — this migration does not attempt `ONLINE` — so each table is locked for the duration. The B-tree fallback indexes can add noticeable storage. | **Yes.** |
| `DenormaliseCopilotChatUserAndTime` | 1810 | Adds and backfills `user_id` / `time_stamp` on `copilot_chats`, then indexes them. The migration's own benchmark records **about 15 s per million rows backfilled plus 6 s per million indexed**. Needs transaction-log headroom. | **Yes**, on editions where `ONLINE` index builds are unavailable. |
| `RetireImportDbHacks` | 1830 | Normally a **millisecond metadata no-op**. It only does real work if the expected indexes are missing *or the wrong shape* — wrong uniqueness on `IX_PageRequestID` / `IX_ai_session_id`, or the wrong collation on `sessions.ai_session_id`. In that case it scans and de-duplicates `dbo.hits` and/or alters `dbo.sessions`, with an index build that is `ONLINE` only on Enterprise / Azure SQL DB / Azure SQL MI. The `hits` and `sessions` paths are independent. | Only in that exceptional fallback case. |
| `RetireUnusedAuditYammerStreamTables` | 1830 | **Effectively instant.** The emptiness test is an `EXISTS`, and the drop path only ever runs against empty tables — no index build or table rewrite. | No. |
| `AgentCostTables`, `AgentCostUserCredits`, `DlpCopilotImpact` | 1830 | Purely **additive** — new empty tables and their FK indexes. Nothing to rewrite. | No. |
| `ShrinkUrlsFullUrlColumn`, `UrlFullUrlNvarchar` | 1626, 1634 | Converts `dbo.urls.full_url` to `nvarchar(850)`, rewriting every row under a schema-modification lock, then builds `IX_urls_full_url`: `ONLINE` on Enterprise / Azure SQL DB / Azure SQL MI, offline elsewhere. The benchmark took about 6 minutes for 10 million URLs held in memory; larger tables on slow storage take hours. See [URLs full URL shrink upgrade](URLs%20Full%20URL%20Shrink%20Upgrade). | **Yes.** |
| `AddAuditEventsOperationIndex`, `AddAuditEventsOperationFK` | 1604 | Indexes `audit_events.operation_id`, clears references to missing operations in batches, then validates a new foreign key by scanning the whole table. The benchmark took about 8 minutes for 10 million audit events; above about 50 million it can take hours. See [Audit events FK upgrade](Audit%20Events%20FK%20Upgrade). | **Yes.** |

Estimate from **your** table sizes before choosing the window: the index builds on the large fact tables (`audit_events`, `hits`, `copilot_chats` and the `*_user_activity_log` tables) are what decide its length. Each migration's XML doc comment carries its own measured figures.

### 64-bit Copilot interaction IDs

**Since Stable 1875, which has been withdrawn** ([PR #1126](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1126)): don't run this upgrade until the replacement build is out. Plan for it only if you import [Copilot interaction history](Copilot%20Reports%20and%20Prompt%20History) and have a lot of it. Otherwise it takes seconds.

**Before the day**

1. **Get an estimate for your database.** Run [`202612221200001_WidenCopilotInteractionIds.sizing.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1875/202612221200001_WidenCopilotInteractionIds.sizing.sql), attached to Stable 1875, against it. It only reads and takes a second or two. It says how many interactions you have, how long to allow, how much free space to leave and how much transaction log will be written. The installer shows the same estimate before it stops anything.
   - Run it with the account that will do the upgrade. SQL hides tables an account has no rights to, and the figures would leave them out. A status of `DON'T USE THESE FIGURES` means that can be the case.
   - The time depends on how fast the service tier may write its log, so run it on the tier you will upgrade on, or compare with the table below.
   - Allow more if the database is geo-replicated or shares a busy elastic pool. Neither has been measured, and the script can't see how full the pool's own storage is.
   - Basic, S0, S1 and elastic pools may show their limit only to the server admin. Without it, the script leaves out the time.
2. **Shorten it if you need to.** Raise the service tier for the upgrade and lower it afterwards.
3. **Rehearse it above about 10 million interactions.** Copy the database, run the manual scripts on the copy and time them:

   ```sql
   CREATE DATABASE [analytics_rehearsal] AS COPY OF [<your database>] (SERVICE_OBJECTIVE = 'P2');
   ```

   The copy holds the same personal data. Protect it the same way, and delete it afterwards.
4. **Know your way back.** Once the upgrade has started, you can only finish it or restore the database. Note the time you start, for a point-in-time restore.

| Azure SQL tier | 1 million interactions | 10 million interactions |
|---|---:|---:|
| Basic | 66 min | |
| S0 | 33 min | |
| S1 | 22 min | |
| S2 | 15 to 17 min | 2 h 57 min |
| S3 | 11 min | |
| Standard elastic pool, 100 DTU | 12 min | |
| P1, or S4 | 5 min | |
| General Purpose, 2 vCores | 3.5 min | |
| P2 | 2.5 min | 26 min |
| Business Critical, 2 vCores | 1.5 min | |
| Hyperscale, 2 vCores | 1 min | |

These were measured with synthetic data. The time grows in proportion to the number of interactions.

**On the day**

1. **Let the installer from 1875 or later do it.** It checks the database first, then stops the WebJobs and the website, upgrades the database, deploys the matching version and starts everything again. It refuses to start the upgrade, with nothing stopped and the database untouched, if:
   - **the database is too full.** Raise its maximum size. Basic can't go above 2 GB, so it may need a higher tier.
   - **the account that upgrades the database doesn't have CONTROL on it.** Make it a member of `db_owner`.
   - **a change of your own is in the way**: for example, a foreign key or a view `WITH SCHEMABINDING` that depends on an ID column, or change tracking on one of the tables. The message says what it is. Remove it for the upgrade, and put it back afterwards.
   - **you import Teams calls and the upgrade could take more than 4 hours.** Microsoft Graph [gives up on a call notification after 4 hours](https://learn.microsoft.com/graph/change-notifications-delivery-webhooks), so calls that end while the website is stopped for longer would be lost. Raise the tier for the upgrade, or have a DBA run the scripts first with the WebJobs stopped and the website left running.

   An older installer that downloads the latest stable release stops everything before this can be checked. The new release then makes the same checks, and ends the upgrade with the database unchanged if one of them fails. The installer starts the website again, and installers from 1861 on start the WebJobs too. An installer from 1855 to 1860 leaves the WebJobs paused until an installation succeeds. Run the new release's installer instead. If you can't do that yet, remove the App Service settings `WEBJOBS_STOPPED` and `AnalyticsUpgradeWebJobsPreviousState` to start the WebJobs.

   While it runs, the installer's log says about how far it is. When one step takes longer than 2 minutes, a `MigrationHeartbeat` line says that it's still working, and names the session it's waiting for if another one is blocking it. `outcome=ConnectionLost` isn't a failure: the connection dropped, and the upgrade carries on with a new one.
2. **If a DBA runs the script instead,** stop both WebJobs first, and the website too unless you need it to keep receiving Teams call notifications. Run script #26 after #25, outside a transaction, as `dbo` or a member of `db_owner`. Then deploy the matching version before you start the WebJobs: older versions can't read the new IDs.
3. **If it stops part-way,** fix the error it reported and run it again. It carries on from where it stopped. Until it finishes, the importer logs error 51232 and saves no Copilot interactions. None are lost: the import reads them again afterwards.
4. **If it's started twice,** the second run waits for the first, then finishes normally. After an hour it gives up with error 51234, and nothing is harmed.

<a id="audit-events-fk-upgrade-when-upgrading-past-the-release-that-introduced-it"></a>
### Upgrading from an older build

These guides apply only if your deployment is older than the build named. Each has its own sizing, steps and checks:

| Upgrading from | Guide | What it covers |
|---|---|---|
| A build before 1846 | [Upgrade from Redis](Upgrade%20from%20Redis) | Runtime state moves from Azure Cache for Redis to the `AnalyticsState` table: the one-off effects on imports, and removing the old cache |
| A build before 1634 | [URLs full URL shrink upgrade](URLs%20Full%20URL%20Shrink%20Upgrade), with its [sizing](URL%20Shrink%20Upgrade%20Sizing) and [runbook](URL%20Shrink%20Upgrade%20Runbook) | Converting `dbo.urls.full_url` to `nvarchar(850)` and indexing it, which rewrites the whole table. [How URLs are shortened](How%20URLs%20Are%20Shortened) explains the 850-character limit |
| A build before 1604 | [Audit events FK upgrade](Audit%20Events%20FK%20Upgrade), with its [runbook](Audit%20Events%20FK%20Upgrade%20Runbook) | Restoring the index and foreign key on `audit_events.operation_id`. On more than about 50 million audit events, validating the key can take from minutes to hours |

The 1604, 1626 and 1634 migrations have no manual scripts: the installer applies them.

## Verify the upgrade

Check all of these. The first three show that the database matches the build; only the last shows that the imports work again.

| Check | Where | Pass |
|---|---|---|
| The database upgrade finished | The installer log, or the **Output** pane of **File → Upgrade Database Schema** | It ends with `Database initialised successfully. Everything worked.` |
| The schema matches the build | Portal: **Administration → Service configuration → Imports and schema** | **Up to date with this build**. *The database is behind this build* means migrations are still pending: see [SQL upgrade troubleshooting](SQL%20Upgrade%20Troubleshooting#the-database-is-behind-this-build---run-the-upgrader) |
| The migrations are recorded | SQL, with the query below | The newest row is the last migration of the build you deployed: `202610230900001_AddCopilotCostPreview` for 1856, 1857, 1859 and 1860 |
| Both WebJobs are running | Azure portal: App Service → **WebJobs** | `Office365ActivityImporter` and `AppInsightsImporter` show **Running** |
| The imports work | Portal: **Administration → Service health → Import liveness** | The Office 365 activity importer completes a cycle after the upgrade. See [Verify](Verify) |

```sql
-- The newest recorded migrations
SELECT TOP (10) MigrationId FROM dbo.__MigrationHistory ORDER BY MigrationId DESC;
```

Then re-enable the report refreshes and schedules you paused. Expect some figures to change: releases fix how data is counted, and the release-specific pages list the one-off effects. Compare reports for the same period, people and settings as before the upgrade.

## If the upgrade fails

| What you see | What to do |
|---|---|
| The installer can't sign in to the database: *Login failed for user '&lt;token-identified principal&gt;'* | [SQL upgrade troubleshooting](SQL%20Upgrade%20Troubleshooting#upgrade-fails-with-login-failed-for-user-token-identified-principal) |
| *The database is behind this build - run the upgrader*, in the portal or in Service health | [SQL upgrade troubleshooting](SQL%20Upgrade%20Troubleshooting#the-database-is-behind-this-build---run-the-upgrader) |
| *The model backing the 'AnalyticsEntitiesContext' context has changed since the database was created* | [SQL upgrade troubleshooting](SQL%20Upgrade%20Troubleshooting#database-schemacontext-model-error) |
| A manual script stops with an error about a prerequisite migration | Run the scripts in order: see [the full script chain](#manual-dba-upgrade-the-full-script-chain) |
| The URL migration stops without changing anything, listing URLs longer than 850 characters | [URL shrink upgrade runbook](URL%20Shrink%20Upgrade%20Runbook#6-if-the-migration-aborts-urls-longer-than-850-chars) |
| The WebJobs stay stopped after the installer finished or was cancelled | [What the installer does](#what-the-installer-does) |
| The imports don't start again | [Verify](Verify) and [Troubleshooting](Troubleshooting) |

### Rolling back

Don't roll back by deploying the older build's packages on their own: older importers mustn't run against a newer schema. Restore the database backup you took before the upgrade, then deploy the packages of the build that matches it, as [Backing up and restoring](#backing-up-and-restoring) describes.

Running migrations backwards doesn't bring data back either. For example, undoing 1856's `UniqueOnlineMeetingIds` doesn't restore the duplicate meeting rows it removed, and undoing 1835's `DropCopilotAdoptionPeriodTables` recreates its tables empty. See also [Upgrade to Build 1856 → Rolling back](Upgrade%20to%20Build%201856#rolling-back).

**Going back from 1859 or later to an older build:** that build's installer can't read the secrets in a configuration file the 1859 installer has saved. Open the `<name>.v1-backup.json` copy in it instead, with the same password, or enter the secrets again before you save ([details](Installer%20Configuration%20Workspace#saved-secrets-and-older-installers-schema-360)). If 1859 has used the Copilot credit history (preview) connection, reconnect it after going back.

## Backing up and restoring

The solution keeps durable state in four places. Back them all up before an upgrade, and agree with your organisation how long backups are kept: they hold the same personal data as the live system.

| What | Where | What's in it | How to back it up |
|---|---|---|---|
| The analytics database | Azure SQL | Every imported fact, plus the settings kept in SQL (the report filter, user organisations), each applied installer configuration (`sys_configs`) and the migration history | Azure SQL's automatic backups support [point-in-time restore](https://learn.microsoft.com/en-us/azure/azure-sql/database/recovery-using-backups) within their retention period. Before an upgrade, also take a copy you control, such as a [database copy](https://learn.microsoft.com/en-us/azure/azure-sql/database/database-copy) |
| Runtime state | Storage account, `AnalyticsState` table | Import checkpoints, Teams deep-analytics refresh tokens, the billing connection, Copilot Adoption settings, investment assumptions, the DLP historical archive and more. See [Runtime state](Runtime%20State%20Reference) | Table storage has no point-in-time restore of its own, so export the table with a tool your organisation approves, such as Azure Storage Explorer. The export holds **credentials** and tenant data: protect it like a secret |
| Secrets | Key Vault | The runtime app's client secret (`appsecret`) and, if you use one, its certificate | Soft delete keeps deleted secrets for the vault's retention period. The runtime app registration is the real source, so you can always create a new secret and run the installer again |
| The installer configuration | The password-protected file you saved | Every installer setting, with secrets encrypted | Keep the file **and its password** in your secure store. Without them, every upgrade starts by re-entering all the settings. From 1859, the first save over an older file also leaves a `<name>.v1-backup.json` copy beside it for older installers: keep it only while you might need it, as it holds the secrets under weaker encryption |

Also record anything that isn't in those four: app settings you added to the App Service by hand (for example `CleanUpConcealedIdentityUsers` or `AzureCostScopes`), and the Entra ID side (both app registrations, their permissions and reply URLs, and who holds the portal roles).

**To restore:**

1. Stop both WebJobs.
2. Restore the database. A point-in-time restore creates a **new** database, so rename it to the original name, or point the solution's connection strings at it.
3. Deploy the packages of the build that matches the restored schema. After restoring a backup taken before an upgrade, that is the **older** build: don't run newer binaries against an older schema, or older importers against a newer one.
4. Restore `AnalyticsState` only if it was lost or damaged. After restoring the database to an earlier point, the checkpoints in Storage can be ahead of it, so the imports don't go back for the gap by themselves. Clear the checkpoints of the imports you need ([how](Runtime%20State%20Reference#forcing-a-re-import-or-retry-by-clearing-state)), bearing in mind that Microsoft's sources only go back so far: about seven days for the audit feed.
5. Start the WebJobs and run the checks in [Verify the upgrade](#verify-the-upgrade).

Rehearse a restore on a copy before you rely on it. Nothing here is a tested recovery-time or recovery-point promise.

## Release-specific upgrade pages

Most releases need only the steps on this page and the admin actions in [Upgrading across several releases](#upgrading-across-several-releases). These have their own page, because they change the database in ways you need to plan for:

- [Upgrade to Build 1856](Upgrade%20to%20Build%201856): four migrations, one of which deletes duplicate Teams meeting rows and can take hours on a busy disk; decisions to make before deploying, and rotating the runtime client secret afterwards.
- [Upgrade to Build 1852](Upgrade%20to%20Build%201852): three additive migrations, and new optional services that stay off until you set them up.

Coming from a build before 1846? Also see [Upgrading from an older build](#upgrading-from-an-older-build). What each release changed is in [Release notes](Release%20Notes) and on [GitHub Releases](https://github.com/pnp/Microsoft365-Analytics-Insights/releases).
