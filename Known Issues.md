## Known Issues & Common Errors

At the time of writing, these are the known issues with the solution.

## This subscription cannot create TextAnalytics until you agree to Responsible AI terms for this resource

**Reason:** the subscription/resource creation request requires the relevant Azure AI terms to be accepted. This error is specific evidence about that request, not a reason to consent to unrelated services or enable prompt processing.

1. Confirm that optional **Azure AI Language** is intended for this deployment; leave it off if it is not needed.
2. Have an authorised subscription operator open **Azure portal → Create a resource → Language service** for the approved subscription/region and review the current responsible-AI terms. Do not create a throwaway billable resource solely to reproduce an old screenshot.
3. Accept terms only through your organisation's approved provisioning process. Retry the matching installer operation after resolving the prerequisite.
4. If creation still fails, inspect the precise Azure operation error for provider registration, policy, region/quota or permission failures rather than repeatedly changing consent.

See [Azure AI Language](https://learn.microsoft.com/en-us/azure/ai-services/language-service/overview) and [responsible AI terms](https://go.microsoft.com/fwlink/?linkid=2164190). Model provisioning and the portal's durable prompt-category opt-in remain separate governance decisions.

## AADSTS65001: The user or administrator has not consented to use the application with ID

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

## Database Schema Migration Errors

Sometimes it may be necessary to manually migrate the database schema outside of the
installer. This is especially so if the target is very large – databases with several
hundred-thousand hits may take some hours to migrate, especially when on performance
levels of \< 100 DTUs.

Recommendation for larger databases:

1. Upscale database tier to Premium.
2. Run the database migration manually.

This should significantly speed up the migration time.

**Steps to manually apply a database migration**:

You can perform the migration in the installer application manually. You need the
connection-string first – get this from the app service configuration:


Use the **matching target release's installer** and review its schema-update operation against the intended database. Keep connection strings private. Follow [Updating the solution](Updating%20the%20solution) for release-specific migration prerequisites, or use the matching manual SQL assets under DBA control; do not stamp a standalone repair as a migration.


The migration can take several hours if the database is an old schema & very large.
Unfortunately, due to Entity Framework limitations there’s little reporting possible
about the progress until it either finishes or fails.

**Important**: this method upgrades the schema to the version that the current
installer/control-panel application knows of, as opposed to the downloaded version.
Make sure it’s the right version of this application – usually the installer that
applies the schema update is the same version as the installer running the install,
but not necessarily.

## SQL Server Persist Security Info Requirement

Because of the connection-reuse design of some of the code, connection strings that sign in with a **SQL login** (a `user id` and password) need
"persist security info=True;". Without
this, you will see unexpected SQL login failures during web-job execution. The installer writes it into the SQL-login connection strings it creates. Connection strings that use **Microsoft Entra ID** carry no password, so they don't need it: the installer writes them with "persist security info=False;".

## User Data Won’t Refresh Correctly

Users are read from Microsoft Graph and then updated by Graph delta queries. If this is the first run after upgrading from a release that used Redis, see [Upgrading from a release that used Redis](Upgrade%20from%20Redis#upgrading-from-a-release-that-used-redis) before treating the full read as a fault. If updates are not being applied correctly, force a full read of users by clearing the user import checkpoint.

Preferred method: open the portal and go to **Administration → User import**, then use **Clear checkpoint**. The page shows the `AnalyticsState` table, partition and row key it will clear.

Manual method: open the solution storage account in Azure Storage Explorer or the Azure portal's Storage browser, go to **Tables → `AnalyticsState`**, filter for `PartitionKey = UserImport`, and delete the row the User import page names. It is `UserDeltaCode-<tenant-id>-v2`, with a suffix added when Entra ID organisation types are configured; `<tenant-id>` is your Entra tenant ID in lower case with hyphens.

The next user import performs a full read and then writes a fresh delta checkpoint. This can take a few hours on a very large tenant, but existing users are updated rather than duplicated. Restarting the WebJob does not clear the persisted checkpoint.

> **Since [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856)** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)), a full read also marks as disabled every user whose Microsoft Entra account no longer exists, so expect the number of enabled users to drop once after upgrading. See [Troubleshooting → Leavers still show as enabled](User%20Import%20Troubleshooting#leavers-still-show-as-enabled-or-the-number-of-enabled-users-drops-after-upgrading).

If no new users or user changes have arrived for weeks and the logs show a `Request_UnsupportedQuery` error for `/users/delta` on every run, the stored token has expired: see [Troubleshooting → New users and user changes stop arriving](User%20Import%20Troubleshooting#new-users-and-user-changes-stop-arriving-expired-user-delta-token).

## Teams data stopped importing from Stable build 1626

**Affects** Stable builds 1626 to 1854 with the Teams import (`GraphTeams`) switched on. **Fixed** in [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856) ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

**Symptom.** Teams, channel, owner, membership and tab data, and Teams deep analytics, stopped updating after upgrading to build 1626 or later. Nothing is logged as an error, and the Teams import still appears to complete. The Teams **usage reports** (user activity and device usage) are a separate import and kept working.

**Cause.** Build 1626 moved to a newer Microsoft Graph SDK, which returns each group's provisioned workloads in a different place. The Teams import kept reading the old place, concluded that no group had a Team, and crawled none.

**Workaround.** None on an affected build. Upgrade to Stable 1856 or later. The first Teams crawl after upgrading reads every Team in the tenant, so it takes far longer than usual. The days the crawl missed can't be filled in afterwards, because each crawl records a snapshot of the day it runs. Details and the new log lines: [Troubleshooting → No Teams, channels or membership data](Troubleshooting#no-teams-channels-or-membership-data-fixed-in-stable-1856).

## Leavers stay enabled in the users table

**Affects** every stable build up to and including 1854. **Fixed** in [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856) ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

**Symptom.** People whose Microsoft Entra account has been disabled or deleted keep `account_enabled = 1` in `dbo.users`, so they still count as enabled users, and Copilot Adoption can't recommend reclaiming their licences.

**Workaround.** None on an affected build. After upgrading, the first complete read of the directory marks them disabled; see [Troubleshooting → Leavers still show as enabled](User%20Import%20Troubleshooting#leavers-still-show-as-enabled-or-the-number-of-enabled-users-drops-after-upgrading) for what to expect and how to trigger it.

## Teams calls stop arriving after the client secret is rotated

**Affects** every stable build up to and including 1854 with the Teams calls import (`Calls`) switched on. **Fixed** in [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856) ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

**Symptom.** After a new client secret is put in place for the runtime app registration, no new rows arrive in `call_records`. Nothing fails loudly: the importer still renews its subscription (`[Calls Webhook] Renewed subscription id '<id>' …`), and the web app logs `CallRecordWebhookController invoked. 0 valid changes; <N> invalid changes.` for every notification Graph sends.

**Cause.** The webhook's Graph subscription carries a `clientState` value that the webhook checks on every notification, and on these builds that value is the client secret the subscription was created with. Graph can't change it, and the importer can't read it back, so it keeps renewing the old subscription, and the webhook, now expecting the new secret, refuses all of its notifications.

**Proposed workaround on an affected build — not yet tested end to end.** Validate this in a non-production deployment before using it: deleting the call-records subscription should make the importer create a new one, with the current secret, on its next cycle. Microsoft Graph lists and deletes a subscription only for the app that created it, so sign in **as the runtime app registration** with its new secret, for example with the Microsoft Graph PowerShell SDK (`Connect-MgGraph -TenantId <tenant id> -ClientSecretCredential <credential>`). Find the subscription whose resource is `/communications/callRecords` and whose notification URL is your web app's `/api/CallRecordWebhook` (`Get-MgSubscription`), and delete it (`Remove-MgSubscription -SubscriptionId <id>`). Do not delete another workload's subscription. Calls that ended while notifications were refused aren't imported.

**Fix.** Upgrade to Stable 1856 or later. From 1856 the importer records which secret it created the subscription with, notices a rotation on its next cycle and replaces the subscription by itself. See [Troubleshooting → The calls webhook no longer sends the client secret](Troubleshooting#the-calls-webhook-no-longer-sends-the-client-secret), which also explains why you should rotate the secret once after upgrading.

## Unexpected Error Installing App Service Contents

App Service content is deployed through the SCM/Kudu endpoint over HTTPS. If this stage fails, check outbound HTTPS/proxy access to `https://<app-name>.scm.azurewebsites.net` and any App Service SCM access restrictions.

Do not delete/recreate the App Service as the first remedy. Although reporting facts are in SQL, the site carries configuration, identities, roles, networking, callbacks and deployment state. Inspect SCM/ARM errors and rerun the matching build after resolving them. The released standalone [deployment script](Manual%20Install%20Deploy%20Binaries#standalone-content-deployment-script) needs ARM read/stop/start rights as well as a publishing path.

## Products/Licenses show internal names instead of friendly names

Current releases update friendly-name mappings when user/licence import completes, matching by SKU part number and preserving assignments/history.

1. Upgrade the mapping data with the matching solution build and let a user import complete.
2. If the directory checkpoint is stale, use **Administration → User import → Clear checkpoint** to force a full read; this does not erase assignments.
3. If a name remains unmapped, keep SKU/mapping evidence privately and investigate the mapping/import outcome.

**Do not truncate/delete licence lookup/type tables as a routine rename fix.** That older advice can break recorded licence history, falsely end/restart assignments, or fail on current references. See [Licence history](Database%20Schema#licence-history).

## Daily `GraphHttp 400` exceptions for `getMicrosoft365CopilotCoworkUsageUserDetail`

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
