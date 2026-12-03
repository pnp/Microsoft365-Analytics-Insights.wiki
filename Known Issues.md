<a id="known-issues--common-errors"></a>
This page is for anyone checking whether a problem is already known, before troubleshooting it. **Open issues and common errors** can happen on current builds, and each comes with a workaround. **Fixed issues** affected earlier builds and are resolved by upgrading: the table says which build fixed each one. For anything else, start at [Troubleshooting](Troubleshooting).

* [Open issues and common errors](#open-issues-and-common-errors)
* [Fixed issues: upgrade to resolve](#fixed-issues-upgrade-to-resolve)

## Open issues and common errors

### Copilot Studio consumption stopped importing (HTTP 403, "Microsoft is refusing Copilot Studio usage reads")

**Affects:** Stable 1852 to 1861 with the **Copilot Studio credits** import switched on ([#914](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/914)). Microsoft has deprecated the routes these builds read, so expect any tenant to be affected; reproduced on a test tenant.

**Symptom:** per-agent and per-person Copilot Studio figures stop at a date and the import fails every day. `agent_cost_import_log` records `agentCosts.import.routeRefused` (1861) or `agentCosts.import.reconnectNeeded` (earlier builds), and the connection page says **Microsoft is refusing Copilot Studio usage reads** (1861) or **Reconnect needed**. Reconnecting fails at the verification step with the same HTTP 403.

**Cause:** those builds read Microsoft's Power Platform licensing *Entitlement Insight* consumption routes. Microsoft has marked them deprecated ([Microsoft Learn](https://learn.microsoft.com/rest/api/power-platform/licensing/entitlement-insight)), and a Microsoft collaborator has said they are intended for internal Microsoft scenarios ([Power CAT Copilot Studio Kit #855](https://github.com/microsoft/Power-CAT-Copilot-Studio-Kit/issues/855#issuecomment-5798837206)). On our test tenant they now refuse every identity we tried with HTTP 403, including accounts with the Power Platform Administrator role and Microsoft's own Azure CLI, and other customers report the same refusal on a related route. **It is not a missing role, consent or broken connection**: giving the account more roles, re-granting consent or reconnecting does not help. Copilot Credits **capacity** and **Azure costs** are unaffected.

**Workaround:** none on those builds. Builds with the usage reports import read Microsoft's [Copilot Credit usage reports API](https://learn.microsoft.com/power-platform/admin/programmability-tutorial-download-copilot-credit-usage-reports) (preview) through the same connection, per agent only. Per-person Copilot Studio credits are not available from any supported Microsoft API any more. See the [Agent costs status note](Agent%20Costs#copilot-studio-consumption-status).

### This subscription cannot create TextAnalytics until you agree to Responsible AI terms for this resource

**Reason:** the subscription/resource creation request requires the relevant Azure AI terms to be accepted. This error is specific evidence about that request, not a reason to consent to unrelated services or enable prompt processing.

1. Confirm that optional **Azure AI Language** is intended for this deployment; leave it off if it is not needed.
2. Have an authorised subscription operator open **Azure portal → Create a resource → Language service** for the approved subscription/region and review the current responsible-AI terms. Do not create a throwaway billable resource solely to reproduce an old screenshot.
3. Accept terms only through your organisation's approved provisioning process. Retry the matching installer operation after resolving the prerequisite.
4. If creation still fails, inspect the precise Azure operation error for provider registration, policy, region/quota or permission failures rather than repeatedly changing consent.

See [Azure AI Language](https://learn.microsoft.com/en-us/azure/ai-services/language-service/overview) and [responsible AI terms](https://go.microsoft.com/fwlink/?linkid=2164190). Model provisioning and the portal's durable prompt-category opt-in remain separate governance decisions.

### AADSTS65001: The user or administrator has not consented to use the application with ID

Where you see this message depends on the build:

* **Stable build 1846 and later:** on the portal's **Administration → Teams permissions** page, after
selecting **Connect to Microsoft Teams**. The page says *"Microsoft Teams isn't connected"* and shows the
code `AADSTS65001`. Signing in to the portal now asks only for `openid email profile`, so the rest
of the portal keeps working; only Teams deep analytics is affected.
* **Before build 1846:** when signing in to the portal. Every sign-in requested the delegated Teams
permissions, so a tenant that hadn't consented to them couldn't use the portal at all — sign-in ended with
this error, `consent_required` or an HTTP 500. A typical server error page:

  ```text
  [ApplicationException: Got error 'Response status code does not indicate success: 400 (Bad Request).' trying to get OAuth token from Azure AD.
  Response body: '{"error":"invalid_grant","error_description":"AADSTS65001: The user or administrator has not consented to use the application with ID '...' named '...'. Send an interactive authorization request for this user and resource. ...","error_codes":[65001],...,"suberror":"consent_required",...}']
  ```

  Upgrade to fix it. Until you can, granting admin consent for the two delegated permissions (below) lets people sign in again.

Either way, the delegated Teams permissions are missing from the runtime app registration, are the wrong
type, or haven't been consented.

* First, check the delegated permissions are present and consented (see
[Portal permissions → Teams deep analytics](Portal%20Permission%20Verification#teams-deep-analytics-delegated-graph-permissions)
and [Prerequisites → Delegated permissions](Runtime%20Permissions#delegated-permissions-optional)).
  * **Note**: "Team.ReadBasic.All" is both an application permission and a delegated
  one. We need specifically the "user delegated" permission. If this distinction is
  incorrect, you will see the above error message.

* Next check the consent URL works by opening this in a browser with a tenant admin
user account:

    <https://login.microsoftonline.com/TENANT_ID/adminconsent?client_id=RUNTIME_APP_CLIENT_ID>

    This should show you the consent form:


    Consent for all the organization too is possible. Ensure you can at least consent
    for yourself.

* Then select **Connect to Microsoft Teams** again. Test in a browser "private/incognito"
window each time, so an older session doesn't get in the way.
* If consent still fails, have the Entra administrator inspect the runtime enterprise application's grants, sign-in failure and Conditional Access policy. Do not revoke unrelated application grants as a first remedy: that can stop other imports. Use the exact delegated scopes in [Portal Permission Verification](Portal%20Permission%20Verification#teams-deep-analytics-delegated-graph-permissions) and Microsoft's [admin-consent procedure](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent).

Still not working? Check there are no enterprise application policies that block any
of the permissions/scopes the web application requests from Entra ID:

* When signing in (build 1846 and later): `openid`, `email`, `profile`
* When connecting to Microsoft Teams — and, before build 1846, at every sign-in: `openid`, `email`,
`profile`, `offline_access`, `Team.ReadBasic.All` (delegated), `ChannelMessage.Read.All` (delegated)

### Database Schema Migration Errors

A schema migration of a very large database can take hours: a database with several hundred thousand hits can take some hours to migrate, especially below 100 DTUs. Because of Entity Framework's limitations, there's little progress reporting until the migration finishes or fails. For a large database:

1. Scale the database up, for example to a Premium tier, for the migration.
2. Run the migration on its own, outside an install: see [SQL upgrade troubleshooting → Forcing schema updates](SQL%20Upgrade%20Troubleshooting#forcing-schema-updates). You need the database's connection string, which is in the App Service configuration; keep it private.

Use the **matching target release's installer**: it migrates the database to the schema of the installer you run, not necessarily the version you downloaded. Follow [Updating the solution](Updating%20the%20solution) for release-specific migration prerequisites, or use the matching manual SQL assets under DBA control; do not stamp a standalone repair as a migration.

### SQL Server Persist Security Info Requirement

Because of the connection-reuse design of some of the code, connection strings that sign in with a **SQL login** (a `user id` and password) need
"persist security info=True;". Without
this, you will see unexpected SQL login failures during web-job execution. The installer writes it into the SQL-login connection strings it creates. Connection strings that use **Microsoft Entra ID** carry no password, so they don't need it: the installer writes them with "persist security info=False;".

### User Data Won’t Refresh Correctly

Users are read from Microsoft Graph and then updated by Graph delta queries. If this is the first run after upgrading from a release that used Redis, see [Upgrading from a release that used Redis](Upgrade%20from%20Redis#upgrading-from-a-release-that-used-redis) before treating the full read as a fault. If updates are not being applied correctly, force a full read of users by clearing the user import checkpoint.

Preferred method: open the portal and go to **Administration → User import**, then use **Clear checkpoint**. The page shows the `AnalyticsState` table, partition and row key it will clear.

Manual method: open the solution storage account in Azure Storage Explorer or the Azure portal's Storage browser, go to **Tables → `AnalyticsState`**, filter for `PartitionKey = UserImport`, and delete the row the User import page names. It is `UserDeltaCode-<tenant-id>-v2`, with a suffix added when Entra ID organisation types are configured; `<tenant-id>` is your Entra tenant ID in lower case with hyphens.

The next user import performs a full read and then writes a fresh delta checkpoint. This can take a few hours on a very large tenant, but existing users are updated rather than duplicated. Restarting the WebJob does not clear the persisted checkpoint.

> **Since [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856)** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)), a full read also marks as disabled every user whose Microsoft Entra account no longer exists, so expect the number of enabled users to drop once after upgrading. See [User import troubleshooting → Leavers still show as enabled](User%20Import%20Troubleshooting#leavers-still-show-as-enabled-or-the-number-of-enabled-users-drops-after-upgrading).

If no new users or user changes have arrived for weeks and the logs show a `Request_UnsupportedQuery` error for `/users/delta` on every run, the stored token has expired: see [User import troubleshooting → New users and user changes stop arriving](User%20Import%20Troubleshooting#new-users-and-user-changes-stop-arriving-expired-user-delta-token).

### Unexpected Error Installing App Service Contents

App Service content is deployed through the SCM/Kudu endpoint over HTTPS. If this stage fails, check outbound HTTPS/proxy access to `https://<app-name>.scm.azurewebsites.net` and any App Service SCM access restrictions.

From Stable 1859 the installer signs in to Kudu with its own Microsoft Entra token. If Kudu refuses the token and SCM basic authentication is off, the install stops with an error that ends *Give the installer account a role that allows publishing to the web app (Website Contributor or Contributor on the web app or its resource group), then re-run the installer.* The installer account needs `Microsoft.Web/sites/publish/Action` on the web app; see [Prerequisites → Installer service principal](Prerequisites#installer-service-principal). The installer doesn't turn basic authentication back on.

Do not delete/recreate the App Service as the first remedy. Although reporting facts are in SQL, the site carries configuration, identities, roles, networking, callbacks and deployment state. Inspect SCM/ARM errors and rerun the matching build after resolving them. The released standalone [deployment script](Manual%20Install%20Deploy%20Binaries#standalone-content-deployment-script) needs ARM read/stop/start rights as well as a publishing path.

### Products/Licenses show internal names instead of friendly names

Current releases update friendly-name mappings when user/licence import completes, matching by SKU part number and preserving assignments/history.

1. Upgrade the mapping data with the matching solution build and let a user import complete.
2. If the directory checkpoint is stale, use **Administration → User import → Clear checkpoint** to force a full read; this does not erase assignments.
3. If a name remains unmapped, keep SKU/mapping evidence privately and investigate the mapping/import outcome.

**Do not truncate/delete licence lookup/type tables as a routine rename fix.** That older advice can break recorded licence history, falsely end/restart assignments, or fail on current references. See [Licence history](Database%20Schema#licence-history).

## Fixed issues: upgrade to resolve

These problems affected earlier builds. Upgrading to the build in **Fixed in**, or any later one, resolves them; where an upgrade needs an action from you, **Details** says what. The four with most impact are described in full below the table.

| Issue | Affected builds | Fixed in | Details |
|---|---|---|---|
| On a site collection with sub-webs, every installer run removes the root web's AITracker registration, so the root web's pages stop being tracked, and adds another registration to each sub-web | Before 1859 | 1859 | Re-run the installer's SharePoint step: [Pages on a site collection's root web aren't tracked](Web%20Tracking%20Troubleshooting#pages-on-a-site-collections-root-web-arent-tracked) |
| Teams, channels and membership stop updating, with no error | 1626 to 1854 | 1856 | [Below](#teams-data-stopped-importing-from-stable-build-1626) |
| Leavers stay enabled in `dbo.users` | Up to 1854 | 1856 | [Below](#leavers-stay-enabled-in-the-users-table) |
| Teams calls stop arriving after the client secret is rotated | Up to 1854 | 1856 | [Below](#teams-calls-stop-arriving-after-the-client-secret-is-rotated) |
| The runtime app registration's client secret is sent with every Teams call notification, and stored in every queued message | Before 1856 | 1856 | Rotate the secret after upgrading: [After upgrading from a build before 1856](Teams%20and%20Calls%20Troubleshooting#after-upgrading-from-a-build-before-1856) |
| Daily `GraphHttp 400` exceptions for the Cowork usage report | 1833 to 1846 | 1849 | [Below](#daily-graphhttp-400-exceptions-for-getmicrosoft365copilotcoworkusageuserdetail) |
| New users and user changes stop arriving once the user import's delta token expires | Up to 1843 | 1846 | [User import troubleshooting](User%20Import%20Troubleshooting#new-users-and-user-changes-stop-arriving-expired-user-delta-token) |
| Nobody can sign in to the portal (`AADSTS65001`) until the delegated Teams permissions are consented | Before 1846 | 1846 | [Above](#aadsts65001-the-user-or-administrator-has-not-consented-to-use-the-application-with-id) |
| A renamed user gets a second row, which splits their history | Before 1856 | 1856 | [Renamed users](User%20Import%20Troubleshooting#renamed-users) |
| Concealed usage-report identities are imported as placeholder users ("two users for the same activity") | Before 1856 | 1856, which also deletes them | [Placeholder users](Usage%20Reports%20and%20Email%20Troubleshooting#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading) |
| A Team's deep-analytics authorisation is deleted after an Entra ID outage or throttling, a Graph outage or the importer's own expired client secret, and lapses after about 90 days | Before 1856 | 1856 | [Teams deep analytics](Teams%20and%20Calls%20Troubleshooting#teams-deep-analytics-when-a-teams-authorisation-is-kept-or-removed) |
| One Team that can't be loaded or saved stops the whole Teams crawl | Before 1856 | 1856 | [One Team that fails doesn't stop the crawl](Teams%20and%20Calls%20Troubleshooting#one-team-that-fails-doesnt-stop-the-crawl) |
| A large meeting is saved with only its first 60 sessions (attendees) | Before 1856 | 1856 | [Calls that fail to import](Teams%20and%20Calls%20Troubleshooting#calls-that-fail-to-import-retries-pauses-and-dead-letters) |
| A failed call is redelivered at once and dead-lettered after the queue's ten deliveries, so a SQL failover of a minute or two can lose every call that arrives during it | Before 1856 | 1856 | [Calls that fail to import](Teams%20and%20Calls%20Troubleshooting#calls-that-fail-to-import-retries-pauses-and-dead-letters) |
| A Microsoft Graph page with no `value` collection is read as empty, so a delta checkpoint can move past rows that were never read | Before 1856 | 1856 | [A Microsoft Graph page has no value collection](Usage%20Reports%20and%20Email%20Troubleshooting#a-microsoft-graph-page-has-no-value-collection) |
| The weekly SharePoint site usage report can miss a Sunday, and a page Graph returns in a form that can't be read is requested again indefinitely, which can hang the import cycle | Before 1856 | 1856 | [SharePoint site usage](Usage%20Reports%20and%20Email%20Troubleshooting#sharepoint-site-usage-weekly-report-isnt-updating) |
| A usage report with two rows for the same person on one date fails on every cycle | Before 1856 | 1856 | [Other usage-report messages](Usage%20Reports%20and%20Email%20Troubleshooting#other-usage-report-messages) |
| A mailbox whose sent-email checkpoint Graph refuses stops importing for good; a `syncStateNotFound` refusal is taken to mean the person has no mailbox | Before 1856 | 1856 | [Sent emails](Usage%20Reports%20and%20Email%20Troubleshooting#sent-emails-a-mailbox-is-read-again-from-the-start-or-its-first-read-takes-several-cycles) |
| A day of web traffic that fails to save is skipped for good: `Failed saving data for day <date>: ... Skipping this day and continuing.` | Before 1856 | 1856 | [A day of web traffic failed to save](Web%20Tracking%20Troubleshooting#a-day-of-web-traffic-failed-to-save) |
| A busy day over the Application Insights query limits halts the web-traffic import: `... automatic query-window splitting is not implemented.` | Before 1856 | 1856 | [Application Insights returned partial results](Web%20Tracking%20Troubleshooting#application-insights-returned-partial-results) |
| Clicks that reach Application Insights late are dropped, and one browser with its clock set ahead stops every click in the tenant being imported until real time catches up; in a shared browser session, everyone but the first person loses their page views and searches | Before 1856 | 1856 | [Clicks, or a second person's page views, are missing](Web%20Tracking%20Troubleshooting#clicks-or-a-second-persons-page-views-are-missing) |
| An error in a web-traffic import cycle ends the **AppInsightsImporter** process, so the WebJob restarts | Before 1856 | 1856 | [A web-traffic import cycle fails](Web%20Tracking%20Troubleshooting#a-web-traffic-import-cycle-fails) |
| When the database can't be read, **Clear checkpoint** on **Administration → User import** clears the wrong row and reports success, while the real checkpoint survives | Before 1856 | 1856 | [Web portal messages](Web%20Portal%20Troubleshooting#web-portal-messages) |
| A Teams Explorer export whose query fails downloads a file with only its header row, which reads as "nobody is dormant" | Before 1856 | 1856 | [Web portal messages](Web%20Portal%20Troubleshooting#web-portal-messages) |
| The web app sends exception details (type, message and stack trace) to any caller, including anonymous ones | Before 1856 | 1856 | [Web portal messages](Web%20Portal%20Troubleshooting#web-portal-messages) |

### Teams data stopped importing from Stable build 1626

**Affects** Stable builds 1626 to 1854 with the Teams import (`GraphTeams`) switched on. **Fixed** in [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856) ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

**Symptom.** Teams, channel, owner, membership and tab data, and Teams deep analytics, stopped updating after upgrading to build 1626 or later. Nothing is logged as an error, and the Teams import still appears to complete. The Teams **usage reports** (user activity and device usage) are a separate import and kept working.

**Cause.** Build 1626 moved to a newer Microsoft Graph SDK, which returns each group's provisioned workloads in a different place. The Teams import kept reading the old place, concluded that no group had a Team, and crawled none.

**Workaround.** None on an affected build. Upgrade to Stable 1856 or later. The first Teams crawl after upgrading reads every Team in the tenant, so it takes far longer than usual. The days the crawl missed can't be filled in afterwards, because each crawl records a snapshot of the day it runs. Details and the log lines: [Teams and calls troubleshooting → No new Teams, channels or membership data](Teams%20and%20Calls%20Troubleshooting#no-new-teams-channels-or-membership-data).

### Leavers stay enabled in the users table

**Affects** every stable build up to and including 1854. **Fixed** in [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856) ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

**Symptom.** People whose Microsoft Entra account has been disabled or deleted keep `account_enabled = 1` in `dbo.users`, so they still count as enabled users, and Copilot Adoption can't recommend reclaiming their licences.

**Workaround.** None on an affected build. After upgrading, the first complete read of the directory marks them disabled; see [User import troubleshooting → Leavers still show as enabled](User%20Import%20Troubleshooting#leavers-still-show-as-enabled-or-the-number-of-enabled-users-drops-after-upgrading) for what to expect and how to trigger it.

### Teams calls stop arriving after the client secret is rotated

**Affects** every stable build up to and including 1854 with the Teams calls import (`Calls`) switched on. **Fixed** in [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856) ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

**Symptom.** After a new client secret is put in place for the runtime app registration, no new rows arrive in `call_records`. Nothing fails loudly: the importer still renews its subscription (`[Calls Webhook] Renewed subscription id '<id>' …`), and the web app logs `CallRecordWebhookController invoked. 0 valid changes; <N> invalid changes.` for every notification Graph sends.

**Cause.** The webhook's Graph subscription carries a `clientState` value that the webhook checks on every notification, and on these builds that value is the client secret the subscription was created with. Graph can't change it, and the importer can't read it back, so it keeps renewing the old subscription, and the webhook, now expecting the new secret, refuses all of its notifications.

**Proposed workaround on an affected build — not yet tested end to end.** Validate this in a non-production deployment before using it: deleting the call-records subscription should make the importer create a new one, with the current secret, on its next cycle. Microsoft Graph lists and deletes a subscription only for the app that created it, so sign in **as the runtime app registration** with its new secret, for example with the Microsoft Graph PowerShell SDK (`Connect-MgGraph -TenantId <tenant id> -ClientSecretCredential <credential>`). Find the subscription whose resource is `/communications/callRecords` and whose notification URL is your web app's `/api/CallRecordWebhook` (`Get-MgSubscription`), and delete it (`Remove-MgSubscription -SubscriptionId <id>`). Do not delete another workload's subscription. Calls that ended while notifications were refused aren't imported.

**Fix.** Upgrade to Stable 1856 or later. From 1856 the importer records which secret it created the subscription with. When it restarts with a new secret it notices the rotation and replaces the subscription by itself, within minutes, and meanwhile the webhook still accepts the old subscription's notifications. See [Teams and calls troubleshooting → Rotating the client secret](Teams%20and%20Calls%20Troubleshooting#rotating-the-client-secret), and [After upgrading from a build before 1856](Teams%20and%20Calls%20Troubleshooting#after-upgrading-from-a-build-before-1856) for why you should rotate the secret once after upgrading.

### Daily `GraphHttp 400` exceptions for `getMicrosoft365CopilotCoworkUsageUserDetail`

**Affects** Stable builds 1833 to 1846 with `GraphCopilotUsageReports` on. **Fixed in [Stable 1849](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1849)** by removing the unsupported Cowork Graph report request; audit-derived Cowork reporting remains.

**Symptom.** Every daily Copilot usage-report run logs four exceptions in Application Insights, one for each URL the import tries:

```text
GraphHttp 400 GET …/getMicrosoft365CopilotCoworkUsageUserDetail(...)
Resource not found for the segment 'getMicrosoft365CopilotCoworkUsageUserDetail'.
```

The Copilot usage-report import log records the failure against the Cowork report (from Stable build 1843 as `Report not available: …`), so the Health page's Data section can show an error for it.

**Cause.** The function doesn't exist in Microsoft Graph. Microsoft's per-user Cowork usage report is only a page in the Microsoft 365 admin centre (**Copilot → Cowork → Usage**), with a CSV export, and has no API. `Resource not found for the segment` means Graph couldn't parse the address; it gives the same answer for any made-up function name. So despite the wording, `Report not available` never meant that the report hadn't reached your tenant yet.

**Impact.** None on your data. No Cowork usage-report row was ever imported on any tenant, so every Cowork figure in Copilot Adoption already came from the Copilot audit log. The `dbo.cowork_usage_user_activity_log` table is empty, and stays.

**Fix.** Upgrade. The release removes the Cowork import: the Copilot usage-report import runs only the three reports Graph provides, an unknown-function error from Graph is now reported as a failure rather than as "not available", and the Health page ignores the retired Cowork row in the import log. Copilot Adoption's Cowork use figures are audit-only; see [Copilot Adoption Sources and Outputs Reference → Cowork use comes from the Copilot audit log](Copilot%20Adoption%20Sources%20and%20Outputs%20Reference#cowork-use-comes-from-the-copilot-audit-log).

**Optional clean-up after upgrading.** One runtime-state row is no longer read or written. In the solution storage account's `AnalyticsState` table, you can delete the row with PartitionKey `ImportSchedule` and RowKey `GraphCopilotUsageReportsLastImported:CoworkUsageUserDetail`. Leaving it does no harm.
