<a id="guide-topics"></a>
**In this section:** [Teams and calls](Teams%20and%20Calls%20Troubleshooting) · [User import](User%20Import%20Troubleshooting) · [Usage reports and email](Usage%20Reports%20and%20Email%20Troubleshooting) · [Web tracking](Web%20Tracking%20Troubleshooting) · [Web portal](Web%20Portal%20Troubleshooting) · [Storage firewall](Storage%20Firewall%20Troubleshooting) · [SQL upgrade](SQL%20Upgrade%20Troubleshooting) · [Message tracing](Message%20Tracing) · [Replaying the calls dead-letter queue](Replaying%20the%20Teams%20calls%20dead-letter%20queue)

This page is for administrators who run Microsoft 365 Advanced Analytics and need to find out why data is missing, late or wrong, or why something fails. Use the symptom index to go to the page that covers your problem. If you don't know where to start, [check that every import is finishing](#check-that-every-import-is-finishing): that and the other checks on this page apply to every import. Your problem may already be fixed in a later build: check [Known issues](Known%20Issues) too.

* [Find your symptom](#find-your-symptom)
* [Check that every import is finishing](#check-that-every-import-is-finishing)
* [Getting problem logs](#getting-problem-logs)
* [No logging in Application Insights](#no-logging-in-application-insights)
* [Audit log data is missing](#audit-log-data-is-missing)
* [Enabling/disabling imports](#enablingdisabling-imports)
* [Network restrictions for App Service HTTPS deployment and SQL](#network-restrictions-for-app-service-https-deployment-and-sql)
* [Power BI refresh troubleshooting](#power-bi-refresh-troubleshooting)
* [Moved sections](#moved-sections): where the sections that used to be on this page went

## Find your symptom

### Installing and upgrading

| Symptom | Go to |
|---|---|
| The installer can't reach SQL or deploy the App Service contents through a firewall or proxy | [Network restrictions](#network-restrictions-for-app-service-https-deployment-and-sql); [Unexpected error installing App Service contents](Known%20Issues#unexpected-error-installing-app-service-contents) |
| `This subscription cannot create TextAnalytics until you agree to Responsible AI terms` | [Known issues](Known%20Issues#this-subscription-cannot-create-textanalytics-until-you-agree-to-responsible-ai-terms-for-this-resource) |
| The installer's SharePoint sign-in fails, or the SPFx package doesn't deploy | [Web tracking → SharePoint install sign-in errors](Web%20Tracking%20Troubleshooting#sharepoint-install-sign-in-errors) |
| An upgrade fails with `Login failed for user '<token-identified principal>'` | [SQL upgrade troubleshooting](SQL%20Upgrade%20Troubleshooting#upgrade-fails-with-login-failed-for-user-token-identified-principal) |
| *The model backing the 'AnalyticsEntitiesContext' context has changed*, or the portal says the database is behind this build | [Database schema/context model error](SQL%20Upgrade%20Troubleshooting#database-schemacontext-model-error); [The database is behind this build](SQL%20Upgrade%20Troubleshooting#the-database-is-behind-this-build---run-the-upgrader) |
| *You don't have access to this database* when you query SQL yourself | [SQL upgrade troubleshooting](SQL%20Upgrade%20Troubleshooting#you-dont-have-access-to-this-database-when-querying-the-sql-database-yourself) |
| An upgrade stops part-way, a manual script fails, or the WebJobs stay stopped afterwards | [Updating the solution → If the upgrade fails](Updating%20the%20solution#if-the-upgrade-fails) |
| Error `51232`: *The upgrade to 64-bit Copilot interaction IDs … is running or was interrupted* (since Stable 1875, [PR #1126](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1126)) | The Copilot interaction tables can't be written to until that upgrade finishes. Run the installer's upgrade, or the manual script, again: it carries on from where it stopped. Everything else keeps working. See [Updating the solution](Updating%20the%20solution#64-bit-copilot-interaction-ids) |
| Error `51230` during the upgrade to 64-bit Copilot interaction IDs (since Stable 1875, [PR #1126](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1126)) | Nothing was changed. The message says why: either the database is too full, so raise its maximum size, or a custom object depends on an ID column, so remove it and put it back after the upgrade. Then run the upgrade again. See [Updating the solution](Updating%20the%20solution#64-bit-copilot-interaction-ids) |
| Error `51234` during the upgrade to 64-bit Copilot interaction IDs (since Stable 1875, [PR #1126](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1126)) | Another run of the same upgrade is still working on this database, and this one has waited an hour for it. Let the first one finish. |
| An upgrade with the installer from Stable 1859 or later stops with *The control-panel app downloaded for this release is older than this installer* | [SQL upgrade troubleshooting](SQL%20Upgrade%20Troubleshooting#the-control-panel-app-downloaded-for-this-release-is-older-than-this-installer) |
| The installer can't download the release packages: `FATAL: Unexpected error of type 'TaskCanceledException'` while downloading, or, since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860) ([PR #867](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/867)), *Could not download … packages of GitHub release*, *… is not the file the release build published* or *GitHub release '…' has no release-manifest.json* | [Install with the installer → If the installer can't download the release](Deployment%20Guidance#if-the-installer-cant-download-the-release) |

### Imports in general

| Symptom | Go to |
|---|---|
| An import never finishes, or you don't know which one is failing | [Check that every import is finishing](#check-that-every-import-is-finishing) |
| No importer telemetry in Application Insights at all | [No logging in Application Insights](#no-logging-in-application-insights) |
| An import you switched on doesn't run, or its data doesn't arrive | [Enabling/disabling imports](#enablingdisabling-imports) |
| `403 AuthorizationFailure` from Azure Table storage, or **BlobCheckpoint** is *Degraded* in Service health | [Storage firewall troubleshooting](Storage%20Firewall%20Troubleshooting) |
| `came back without its 'value' collection` | [A Microsoft Graph page has no value collection](Usage%20Reports%20and%20Email%20Troubleshooting#a-microsoft-graph-page-has-no-value-collection) |
| The imports finish, but the data looks wrong | [Message tracing](Message%20Tracing): see exactly what the APIs returned |

### Users and licences

| Symptom | Go to |
|---|---|
| New users or changes to users stop arriving | [User import troubleshooting](User%20Import%20Troubleshooting#new-users-and-user-changes-stop-arriving-expired-user-delta-token); [User data won't refresh correctly](Known%20Issues#user-data-wont-refresh-correctly) |
| Leavers still count as enabled, or the number of enabled users dropped after upgrading | [User import troubleshooting](User%20Import%20Troubleshooting#leavers-still-show-as-enabled-or-the-number-of-enabled-users-drops-after-upgrading) |
| A renamed user, or `User import - identity conflicts: <N> user(s) quarantined` | [User import troubleshooting → Renamed users](User%20Import%20Troubleshooting#renamed-users) |
| A person shows as licensed or unlicensed when they shouldn't | [User import troubleshooting](User%20Import%20Troubleshooting#a-person-shows-as-unlicensed-or-licensed-when-they-shouldnt) |
| Licences show internal names instead of product names | [Known issues](Known%20Issues#productslicenses-show-internal-names-instead-of-friendly-names) |
| The number of users, or past usage-report totals, fell after upgrading to 1856 | [Placeholder users from concealed usage reports](Usage%20Reports%20and%20Email%20Troubleshooting#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading) |

### Teams and calls

| Symptom | Go to |
|---|---|
| No new Teams, channels, owners or members | [Teams and calls → No new Teams data](Teams%20and%20Calls%20Troubleshooting#no-new-teams-channels-or-membership-data) |
| A Team's deep analytics stopped, or it has to be authorised again | [Teams and calls → Teams deep analytics](Teams%20and%20Calls%20Troubleshooting#teams-deep-analytics-when-a-teams-authorisation-is-kept-or-removed) |
| No new rows in `call_records` | [Teams and calls → No calls data](Teams%20and%20Calls%20Troubleshooting#no-calls-data-in-database) |
| `CallImport outcome: ... outcome=Retry` or `DeadLettered`, or `Teams calls import paused` | [Teams and calls → Calls that fail to import](Teams%20and%20Calls%20Troubleshooting#calls-that-fail-to-import-retries-pauses-and-dead-letters) |
| Calls stop after you rotate the client secret, or `CallRecordWebhookController invoked. 0 valid changes` | [Teams and calls → Rotating the client secret](Teams%20and%20Calls%20Troubleshooting#rotating-the-client-secret) |
| You upgraded from a build before 1856 and need to rotate the client secret | [Teams and calls → After upgrading from a build before 1856](Teams%20and%20Calls%20Troubleshooting#after-upgrading-from-a-build-before-1856) |
| Dead-lettered calls to put back on the queue | [Replaying the Teams calls dead-letter queue](Replaying%20the%20Teams%20calls%20dead-letter%20queue) |

### Usage reports, email and the audit log

| Symptom | Go to |
|---|---|
| Usage reports stop arriving with `usage reports have associated user email concealed` | [Usage reports are refused because identities are concealed](Usage%20Reports%20and%20Email%20Troubleshooting#usage-reports-are-refused-because-identities-are-concealed) |
| The SharePoint site usage report isn't updating | [SharePoint site usage (weekly report)](Usage%20Reports%20and%20Email%20Troubleshooting#sharepoint-site-usage-weekly-report-isnt-updating) |
| A mailbox's sent emails are read again from the start, or its first read takes several cycles | [Sent emails](Usage%20Reports%20and%20Email%20Troubleshooting#sent-emails-a-mailbox-is-read-again-from-the-start-or-its-first-read-takes-several-cycles) |
| No SharePoint, Copilot, Power Platform or DLP audit events | [Audit log data is missing](#audit-log-data-is-missing) |
| Copilot Studio or agent costs are missing | [Agent costs verification and troubleshooting](Agent%20Costs%20Verification%20and%20Troubleshooting) |

### Web tracking

| Symptom | Go to |
|---|---|
| A day of web traffic is missing, or `Failed saving data for day` | [Web tracking → A day of web traffic failed to save](Web%20Tracking%20Troubleshooting#a-day-of-web-traffic-failed-to-save) |
| `Application Insights returned partial <type> results` | [Web tracking → Partial results](Web%20Tracking%20Troubleshooting#application-insights-returned-partial-results) |
| Clicks, or a second person's page views, are missing | [Web tracking → Clicks and shared sessions](Web%20Tracking%20Troubleshooting#clicks-or-a-second-persons-page-views-are-missing) |
| `Import cycle failed: <error>. Trying again after the normal pause.` | [Web tracking → A web-traffic import cycle fails](Web%20Tracking%20Troubleshooting#a-web-traffic-import-cycle-fails) |
| Page load times look ten times too fast, or jump about tenfold after upgrading to Stable 1859 | [Web tracking → Repairing page load times](Web%20Tracking%20Troubleshooting#repairing-page-load-times-stored-by-older-builds) |
| SharePoint page properties don't arrive in SQL | [Web tracking → Unexpected SharePoint page properties](Web%20Tracking%20Troubleshooting#unexpected-sharepoint-page-properties) |
| The tracker script is blocked on SharePoint pages | [Enable CSP for AITracker](For-Web-Tracking-Only-Enable-AITracker-in-CSP) |

### Web portal and Power BI

| Symptom | Go to |
|---|---|
| A message, an error page or a `-` in the portal | [Web portal troubleshooting](Web%20Portal%20Troubleshooting#web-portal-messages) |
| A Copilot Adoption, billing, prompt-category, leadership or catalogue page fails or is empty | [Web portal troubleshooting → Optional-feature symptoms](Web%20Portal%20Troubleshooting#optional-feature-symptoms) |
| Copilot Adoption opens, but its figures are blank or unexpected, it shows a warning, or the report is slow | [Copilot Adoption troubleshooting](Copilot%20Adoption%20Troubleshooting#start-with-the-symptom) |
| A **403**, or a missing menu item | [Portal permission verification](Portal%20Permission%20Verification) |
| `AADSTS65001` when you connect to Microsoft Teams | [Known issues](Known%20Issues#aadsts65001-the-user-or-administrator-has-not-consented-to-use-the-application-with-id) |
| A Power BI refresh says a SQL object is missing | [Power BI refresh troubleshooting](#power-bi-refresh-troubleshooting) |

## Check that every import is finishing

<a id="general-troubleshooting"></a>

Troubleshooting an import takes two steps:

1. Find out which imports are finishing, from the "finished" event each one sends.
2. For each import that isn't finishing, read its logs and errors: see [Getting problem logs](#getting-problem-logs).

Two WebJobs do the importing:

* **AppInsightsImporter** copies SharePoint web tracking (page views, clicks and searches) from Application Insights into SQL. See [Web Tracking Troubleshooting](Web%20Tracking%20Troubleshooting).
* **Office365ActivityImporter** imports everything else. Each cycle runs in this order, skipping whatever isn't switched on or isn't due yet:

   1. **Teams calls.** The web-job listens to the calls Service Bus queue all the time, separately from the cycle.
   2. **The Graph import:** user metadata, Copilot usage reports, the Agent 365 package catalog, Teams (teams, channels, owners, members and tabs, plus deep analytics of channel messages for authorised Teams: keywords, sentiment and languages), sent emails, and Copilot interaction history.
   3. **The audit log** (Office 365 Management Activity API): SharePoint, Copilot, Power Platform and DLP events, as enabled.
   4. Agent and Copilot costs, the Copilot Adoption leadership group, and the [placeholder-user cleanup](Usage%20Reports%20and%20Email%20Troubleshooting#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading).
   5. **The Microsoft 365 usage reports**, including Teams user activity and device usage, once a day. They start in the background at the end of the cycle, so the next cycles don't wait for them.

A successful section emits `FinishedSectionImport`, with how long it took; a full job lap emits `FinishedImportCycle`, with the total time taken. Expect events only for enabled work, at its cadence—not every section on every cycle:

* **AppInsightsImporter**
  * FinishedSectionImport - Hits import, plus Hit updates, Searches, Page updates and Clicks when a day had any
  * FinishedImportCycle - **AppInsightsImporter**
* **Office365ActivityImporter**
  * FinishedSectionImport - User metadata refresh
  * FinishedSectionImport - Copilot usage reports
  * FinishedSectionImport - Agent 365 package catalog
  * FinishedSectionImport - Teams import
  * FinishedSectionImport - Sent emails import
  * FinishedSectionImport - Copilot interaction history import
  * FinishedSectionImport - Audit events import
  * FinishedSectionImport - Usage reports (once a day, in the background, so it can arrive after the cycle's own event)
  * FinishedImportCycle - **Office365ActivityImporter**

**User Teams apps refresh is retired**, not a missing healthy-job requirement. Optional Copilot/billing/catalog flows also have their own outcome/status records; inspect those rather than assuming a generic section completion proves their data is complete.

A section that fails sends no `FinishedSectionImport`, so its absence doesn't say why. From Stable 1856 each step of a cycle (the audit-log import, the Graph import and each of its sections, the cost imports and so on, and the App Insights web-traffic import) also sends an `ImportStage` event when it ends, including when it fails, with the outcome and the kind of failure. The heartbeat shows which step is running now. See [Reading an importer log export](Monitoring#reading-an-importer-log-export).

Check events in Application Insights:

```kql
customEvents
| where timestamp > ago(24h)
| where name in ("FinishedSectionImport", "FinishedImportCycle")
```

This will give you all section finished events from both importer jobs. If you just want the activity imports, run this:

```kql
customEvents | where (name == "FinishedSectionImport" or name == "FinishedImportCycle") and operation_Name == "Office365ActivityImporter"
```

If you are missing any of those events within a 24-hour period, and `ImportJobSettings` is set to import them, find out why with the [symptom index](#find-your-symptom) and [Getting problem logs](#getting-problem-logs).

## Getting problem logs

When an import isn't finishing:

1. Read the errors and warnings it logs. The topic pages quote the lines to search for, and [Monitoring → Example Log Analytics queries](Monitoring#example-log-analytics-queries) has queries for each WebJob.
2. Check whether its `FinishedSectionImport` event appears (see [above](#check-that-every-import-is-finishing)).
3. Check the App Service plan's free memory especially. With a lot of data, an import can crash from running out of memory. It can also be worth temporarily scaling the App Service plan up to a much larger SKU, to check whether the problem is performance.
4. To isolate one import, switch the others off in `ImportJobSettings` (see [Enabling/disabling imports](#enablingdisabling-imports)), then check that each import in turn finishes without fatal exceptions. Do this only in an approved maintenance or test window, note the old settings and restore them afterwards: it stops the other imports and can leave gaps in their data.

If you find a fatal exception and it isn’t obvious what the cause is, please [open a GitHub issue](https://github.com/pnp/Microsoft365-Analytics-Insights/issues) with the details. We may need your configuration to reproduce the error with a debugger — **redact any secrets and real user data before sharing logs or configuration**.

If the imports finish but the data looks wrong, [message tracing](Message%20Tracing#message-tracing) shows you exactly what the APIs returned.

## No logging in Application Insights

If importer telemetry is absent, inspect its WebJob log under `C:\home\data\jobs\continuous` and its configured Application Insights connection. A model/schema mismatch can prevent startup before logging initialises, but absent telemetry alone does not establish that cause. Verify the matching build's schema and the first exception. See [Monitoring → Web-job log files](Monitoring#web-job-log-files).

## Audit log data is missing

<a id="no-events-data-in-database"></a><a id="office365activityimporter-web-job-restarts"></a>

The audit log (the Office 365 Management Activity API) is the source of the SharePoint, Copilot, Power Platform and DLP events. If none arrive:

1. Check that the **Office365ActivityImporter** WebJob is running, and look for its exceptions in Application Insights.
2. Check that each audit-based import has its feed in `ContentTypesListAsString`: see [Enabling/disabling imports](#enablingdisabling-imports). A feed that isn't listed isn't subscribed, and nothing reports an error.
3. **If only SharePoint and OneDrive events are missing:** with `ActivityLog` (SharePoint audit) switched on and **`dbo.org_urls`** empty, each audit import logs this warning, and the other workloads still import: `No org URLs found in database. SharePoint/OneDrive audit events will be treated as out of scope; non-SharePoint Activity API workloads can still import.` Configure the genuine intended site roots and `exact_match` behavior; do not insert a dummy row merely to get Copilot/Power Platform to run. See [URL scope](Manual%20Install%20Web%20Tracking%20and%20Config#configure-filtered-urls). Older builds stopped instead, with `FATAL ERROR: No org URLs found in database!`, and the WebJob restarted.

## Enabling/disabling imports


Which imports run is set by the `ImportJobSettings` app setting: a `;`-separated list of flags, such as `GraphUsersMetadata=True;Copilot=True;GraphUsageReports=True`. A flag that's missing, or set to `False`, is off. There are 16 flags: `ActivityLog`, `Copilot`, `ImportPowerPlatform`, `ImportDlp`, `WebTraffic`, `GraphUsersMetadata`, `GraphUsageReports`, `GraphTeams`, `GraphCopilotUsageReports`, `CopilotInteractionHistory`, `Calls`, `SentEmails`, `CopilotStudioCredits`, `AzureCostManagement`, `Agent365PackageCatalog` and `CopilotCostManagement`. See [Configuration reference → What to import](Configuration%20Reference#what-to-import--importjobsettings) for what each one does and what it needs.

**Change them in the installer.** Choose the imports in the [Installer Configuration Workspace](Installer%20Configuration%20Workspace) and run the installer. It writes `ImportJobSettings`, together with the two settings that depend on it:

* `ContentTypesListAsString`: the Office 365 Management Activity API feeds the importer subscribes to. `ActivityLog` needs `Audit.SharePoint`; `Copilot` and `ImportPowerPlatform` need `Audit.General`; `ImportDlp` needs `DLP.All`. The importer subscribes only to the feeds this setting lists, and doesn't check it against the flags.
* `CopilotCostConnectionEnabled`: `true` when `CopilotCostManagement` is on, so the web app and the importer agree whether the Copilot credit history preview is on.

**Change them by hand in App Service** only for a temporary change, such as pausing one import during an incident:

1. Open **App Service → Settings → Environment variables → ImportJobSettings**. Change only the flag you need, and keep the rest of the semicolon-separated value. Applying the setting restarts the app; see [App Service settings](https://learn.microsoft.com/en-us/azure/app-service/configure-common).
2. If you switch on `ActivityLog`, `Copilot`, `ImportPowerPlatform` or `ImportDlp`, also add its feed, as listed above, to `ContentTypesListAsString`, separated by `;`. Otherwise that feed isn't subscribed and its data doesn't arrive, and nothing reports an error. If you switch on `CopilotCostManagement`, also set `CopilotCostConnectionEnabled` to `true`.
3. Make the same change in the installer's configuration before the installer next runs. Every installer run, including every upgrade, writes these three settings again from its saved configuration, and so undoes a change made only in App Service.

The next import cycle skips whatever isn’t enabled.

## Network restrictions for App Service HTTPS deployment and SQL


Some customers have firewall restrictions that limit outbound traffic. The installer needs:

- TCP 1433 to the configured SQL Server.
- HTTPS/443 to the App Service SCM endpoint: `https://<app-name>.scm.azurewebsites.net`.

The **Test configuration** function validates SQL connectivity and can auto-detect an existing SQL target. App Service content is deployed through Kudu ZIP deployment over HTTPS, so FTP control/data ports and passive-mode firewall rules are not required.

If deployment cannot reach the SCM endpoint, the install log reports an App Service HTTPS deployment error. Check DNS resolution, outbound HTTPS policy, proxy configuration, App Service public/private access, and SCM access restrictions.

For private-only deployments, run the installer from a machine connected to the configured VNet and able to resolve the private SCM endpoint.

For deployment failures, distinguish SCM transport/authentication from the standalone script's required **ARM read/stop/start** rights and explicit resource-group/subscription target. A profile can upload but cannot by itself perform those management operations; rerun partial extraction with the same build after resolving the cause. See also [Unexpected error installing App Service contents](Known%20Issues#unexpected-error-installing-app-service-contents).

## Power BI refresh troubleshooting

If a Power BI report refresh reports a missing SQL object, open its data-source/Power Query settings and confirm that the expected reporting views exist in the selected database. Check the installed schema and SQL extensions before remapping a view. Do not recreate views from an unrelated build. See [Power BI refresh troubleshooting](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-troubleshooting-refresh-scenarios).

A report created from a template can also lose its references to some SQL views; why isn't clear. To fix them in Power BI Desktop:

1. Select **Transform data**.
2. Find each table showing a yellow exclamation mark, and select **Edit Settings**. This opens a list of the database's tables and views.
3. Select the view with the same name, and select **OK**.
4. Select **Close & Apply**, then refresh the data again.

## Moved sections

The sections that used to be on this page have moved to topic pages. Their old links still arrive here; follow the link to the new location.

**To [Teams and Calls Troubleshooting](Teams%20and%20Calls%20Troubleshooting):**

* <a id="teams-calls-events-data-issues"></a>Teams, calls and events data issues → [Teams and Calls Troubleshooting](Teams%20and%20Calls%20Troubleshooting)
* <a id="no-teams-channels-or-membership-data-fixed-in-stable-1856"></a><a id="no-teams-channels-or-membership-data-fixed-in-the-next-release"></a>No Teams, channels or membership data → [No new Teams, channels or membership data](Teams%20and%20Calls%20Troubleshooting#no-new-teams-channels-or-membership-data)
* <a id="teams-deep-analytics-when-a-teams-authorisation-is-kept-or-removed"></a>Teams deep analytics: when a Team's authorisation is kept or removed → [Teams deep analytics](Teams%20and%20Calls%20Troubleshooting#teams-deep-analytics-when-a-teams-authorisation-is-kept-or-removed)
* <a id="no-calls-data-in-database"></a>No calls data in database → [No calls data in database](Teams%20and%20Calls%20Troubleshooting#no-calls-data-in-database)
* <a id="calls-that-fail-to-import-retries-pauses-and-dead-letters"></a>Calls that fail to import: retries, pauses and dead-letters → [Calls that fail to import](Teams%20and%20Calls%20Troubleshooting#calls-that-fail-to-import-retries-pauses-and-dead-letters)
* <a id="the-calls-webhook-no-longer-sends-the-client-secret"></a>The calls webhook no longer sends the client secret → [How the calls webhook authenticates notifications](Teams%20and%20Calls%20Troubleshooting#how-the-calls-webhook-authenticates-notifications), [Rotating the client secret](Teams%20and%20Calls%20Troubleshooting#rotating-the-client-secret) and [After upgrading from a build before 1856](Teams%20and%20Calls%20Troubleshooting#after-upgrading-from-a-build-before-1856)

**To [Usage Reports and Email Troubleshooting](Usage%20Reports%20and%20Email%20Troubleshooting):**

* <a id="usage-report-and-sent-email-issues"></a>Usage report and sent-email issues → [Usage Reports and Email Troubleshooting](Usage%20Reports%20and%20Email%20Troubleshooting)
* <a id="usage-reports-are-refused-because-identities-are-concealed"></a>Usage reports are refused because identities are concealed → [Usage reports are refused](Usage%20Reports%20and%20Email%20Troubleshooting#usage-reports-are-refused-because-identities-are-concealed)
* <a id="placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading"></a>Placeholder users from concealed usage reports are deleted after upgrading → [Placeholder users](Usage%20Reports%20and%20Email%20Troubleshooting#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading)
* <a id="sharepoint-site-usage-weekly-report-isnt-updating"></a>SharePoint site usage (weekly report) isn't updating → [SharePoint site usage](Usage%20Reports%20and%20Email%20Troubleshooting#sharepoint-site-usage-weekly-report-isnt-updating)
* <a id="other-usage-report-messages"></a>Other usage-report messages → [Other usage-report messages](Usage%20Reports%20and%20Email%20Troubleshooting#other-usage-report-messages)
* <a id="sent-emails-a-mailbox-is-read-again-from-the-start-or-its-first-read-takes-several-cycles"></a>Sent emails: a mailbox is read again from the start, or its first read takes several cycles → [Sent emails](Usage%20Reports%20and%20Email%20Troubleshooting#sent-emails-a-mailbox-is-read-again-from-the-start-or-its-first-read-takes-several-cycles)
* <a id="a-microsoft-graph-page-has-no-value-collection"></a>A Microsoft Graph page has no value collection → [A Microsoft Graph page has no value collection](Usage%20Reports%20and%20Email%20Troubleshooting#a-microsoft-graph-page-has-no-value-collection)

**To [Web Tracking Troubleshooting](Web%20Tracking%20Troubleshooting):**

* <a id="web-traffic-import-issues-application-insights"></a>Web traffic import issues (Application Insights) → [Web Tracking Troubleshooting](Web%20Tracking%20Troubleshooting)
* <a id="a-day-of-web-traffic-failed-to-save"></a>A day of web traffic failed to save → [A day of web traffic failed to save](Web%20Tracking%20Troubleshooting#a-day-of-web-traffic-failed-to-save)
* <a id="application-insights-returned-partial-results"></a>Application Insights returned partial results → [Application Insights returned partial results](Web%20Tracking%20Troubleshooting#application-insights-returned-partial-results)
* <a id="clicks-or-a-second-persons-page-views-are-missing"></a>Clicks, or a second person's page views, are missing → [Clicks, or a second person's page views, are missing](Web%20Tracking%20Troubleshooting#clicks-or-a-second-persons-page-views-are-missing)
* <a id="the-web-job-keeps-running-after-a-failed-cycle"></a>The web job keeps running after a failed cycle → [A web-traffic import cycle fails](Web%20Tracking%20Troubleshooting#a-web-traffic-import-cycle-fails)
* <a id="sharepoint-install-sign-in-errors"></a>SharePoint install sign-in errors → [SharePoint install sign-in errors](Web%20Tracking%20Troubleshooting#sharepoint-install-sign-in-errors)
* <a id="the-browser-doesnt-open-or-the-install-hangs-at-sign-in"></a>The browser doesn't open, or the install hangs at sign-in → [The browser doesn't open](Web%20Tracking%20Troubleshooting#the-browser-doesnt-open-or-the-install-hangs-at-sign-in)
* <a id="aadsts65001-aadsts7000112-aadsts700016-or-aadsts50105"></a>`AADSTS65001`, `AADSTS7000112`, `AADSTS700016` or `AADSTS50105` → [Installer sign-in errors](Web%20Tracking%20Troubleshooting#aadsts65001-aadsts7000112-aadsts700016-or-aadsts50105)
* <a id="access-denied-uploading-or-deploying-the-spfx-package"></a>"Access denied" uploading or deploying the SPFx package → ["Access denied"](Web%20Tracking%20Troubleshooting#access-denied-uploading-or-deploying-the-spfx-package)
* <a id="aadsts50194-after-entering-your-own-sign-in-app-id"></a>`AADSTS50194` after entering your own sign-in app ID → [`AADSTS50194`](Web%20Tracking%20Troubleshooting#aadsts50194-after-entering-your-own-sign-in-app-id)
* <a id="the-spfx-package-uploaded-but-wasnt-deployed"></a>The SPFx package uploaded but wasn't deployed → [The SPFx package uploaded but wasn't deployed](Web%20Tracking%20Troubleshooting#the-spfx-package-uploaded-but-wasnt-deployed)
* <a id="classic-pages-arent-tracked-and-the-log-mentions-set-sposite"></a>Classic pages aren't tracked, and the log mentions `Set-SPOsite` → [Classic pages aren't tracked](Web%20Tracking%20Troubleshooting#classic-pages-arent-tracked-and-the-log-mentions-set-sposite)
* <a id="unexpected-sharepoint-page-properties"></a>Unexpected SharePoint page properties → [Unexpected SharePoint page properties](Web%20Tracking%20Troubleshooting#unexpected-sharepoint-page-properties)

**To other pages:**

* <a id="web-portal-messages"></a>Web portal messages → [Web Portal Troubleshooting](Web%20Portal%20Troubleshooting#web-portal-messages)
* <a id="user-data-issues"></a>User data issues → [User Import Troubleshooting](User%20Import%20Troubleshooting)
