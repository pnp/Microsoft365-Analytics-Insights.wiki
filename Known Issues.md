## Known Issues & Common Errors

At the time of writing, these are the known issues with the solution.

## This subscription cannot create TextAnalytics until you agree to Responsible AI terms for this resource

**Reason**: everyone must agree to responsible AI usage before deploying any AI resource
in Azure. More information: <https://go.microsoft.com/fwlink/?linkid=2164190>

**Workaround**: create a dummy text analytics service (also called "Language service")
in the portal & agree terms there, then delete it.

Find "language" in the Azure portal:

![Graphical user interface, text, application, chat or text message Description automatically generated](media/known-issues-this-subscription-cannot-create-textanalytics-until-you-agre.png)

Create a new resource:

![Graphical user interface, text, application Description automatically generated](media/known-issues-this-subscription-cannot-create-textanalytics-until-you-agre-2.png)

You’ll be shown a screen with the features of the service.
Click at the bottom of the page:

![Graphical user interface, text Description automatically generated](media/known-issues-this-subscription-cannot-create-textanalytics-until-you-agre-3.png)

Fill out the form. You can create either the actual service the solution will use, or a
test one to later delete.

The important part is to agree to responsible AI usage:

![Graphical user interface, text, application, email Description automatically generated](media/known-issues-this-subscription-cannot-create-textanalytics-until-you-agre-4.png)

Once agreed to the terms you won’t need to do so again, and the installer can
automatically create the resource from an ARM template.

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
[Portal permissions → Teams deep analytics](Portal%20Permissions#teams-deep-analytics-delegated-graph-permissions)
and [Prerequisites → Delegated permissions](Prerequisites#delegated-permissions-optional)).
  * **Note**: "Team.ReadBasic.All" is both an application permission and a delegated
  one. We need specifically the "user delegated" permission. If this distinction is
  incorrect, you will see the above error message.

* Next check the consent URL works by opening this in a browser with a tenant admin
user account:

    <https://login.microsoftonline.com/TENANT_ID/adminconsent?client_id=RUNTIME_APP_CLIENT_ID>

    This should show you the consent form:

    ![Text Description automatically generated](media/known-issues-aadsts65001-the-user-or-administrator-has-not-consented-to-u.png)

    Consent for all the organization too is possible. Ensure you can at least consent
    for yourself.

* Then select **Connect to Microsoft Teams** again. Test in a browser "private/incognito"
window each time, so an older session doesn't get in the way.
* Failing all these, try revoking the Graph permissions of the runtime application and
consenting again either from Azure AD portal or the URL above.

    ![Graphical user interface, application Description automatically generated](media/known-issues-aadsts65001-the-user-or-administrator-has-not-consented-to-u-2.png)

    ...and then:

    ![Table Description automatically generated](media/known-issues-table-description-automatically-generated.png)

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

![Graphical user interface, application Description automatically generated](media/known-issues-database-schema-migration-errors.png)

Open the control-panel application and select this option:

![Graphical user interface, text, application, chat or text message Description automatically generated](media/known-issues-database-schema-migration-errors-2.png)

From this form you can copy your connection string in, accept the warning, and upgrade
manually:

![Graphical user interface, text, application, email Description automatically generated](media/known-issues-database-schema-migration-errors-3.png)

The migration can take several hours if the database is an old schema & very large.
Unfortunately, due to Entity Framework limitations there’s little reporting possible
about the progress until it either finishes or fails.

**Important**: this method upgrades the schema to the version that the current
installer/control-panel application knows of, as opposed to the downloaded version.
Make sure it’s the right version of this application – usually the installer that
applies the schema update is the same version as the installer running the install,
but not necessarily.

## SQL Server Persist Security Info Requirement

Because of the connection-reuse design of some of the code,
"persist security info=True;" is required for the connection-strings used. Without
this, you will see unexpected SQL login failures during web-job execution.

## User Data Won’t Refresh Correctly

Users are read from Graph and updated when needed thanks to the Graph delta
functionality. If for some reason user updates aren’t being applied correctly, you can
force a full read of users again by deleting the delta token in Redis. The key name
is formed from your tenant ID, and depends on the build:

| Build | Key |
|---|---|
| Stable 1830 and earlier | `UserDeltaCode-<tenant-id>` |
| Stable 1832 and later | `UserDeltaCode-<tenant-id>-v2` |

For example, `UserDeltaCode-00000000-0000-0000-0000-000000000000-v2`.

![Graphical user interface, application Description automatically generated](media/known-issues-user-data-wont-refresh-correctly.png)

In Azure portal you can connect to the Redis console (or use your own connection).

Run `del <key>` with the key name formed above.

Verify this worked by executing `exists <key>`, which returns `0` once the key is gone.

If no new users or user changes have arrived for weeks and the logs show a `Request_UnsupportedQuery` error for `/users/delta` on every run, the stored token has expired: see [Troubleshooting → New users and user changes stop arriving](Troubleshooting#new-users-and-user-changes-stop-arriving-expired-user-delta-token).

On builds that have it, you can do this from the web portal instead of the Redis console: **Administration → User import → Clear checkpoint**. See [Web portal → User import](Web%20Portal#user-import).

## Unexpected Error Installing App Service Contents

App Service content is deployed through the SCM/Kudu endpoint over HTTPS. If this stage fails, check outbound HTTPS/proxy access to `https://<app-name>.scm.azurewebsites.net` and any App Service SCM access restrictions.

If the App Service was only partially configured, you can delete it and let the installer recreate it on the next run. The App Service is a compute container and holds no irreplaceable analytics data.

## Products/Licenses show internal names instead of friendly names

The products and licenses information stored internally in the solution needs to be
updated from time to time. This update is done when the solution gets updated, but
the information that is stored in the database does not get updated with it. In order
to update them the database information regarding licenses must be cleared and a
full sync of the users needs to be completed.

> ⚠️ **From the next stable release after build 1846, let a user import complete before you clear anything.** That release records licence history, and it moves a renamed licence type's assignments, and their history, to the new name by itself, matched by SKU part number. Clearing the tables as below breaks that history: the next refresh records every assignment as ending and a new one starting, as if everyone had lost and regained every licence. See [Database schema → Licence history](Database%20Schema#licence-history).

1. Clear the licenses information.
    Run the following statement in the database.

    ```sql
    TRUNCATE TABLE dbo.user_license_type_lookups
    DELETE FROM dbo.license_types
    ```

1. Force a full sync of the users.

    On builds that have it, use **Administration → User import → Clear checkpoint** in the web portal. Otherwise:

    1. Open the redis console in the Azure portal.
    1. Run the following to get the delta token key: `keys UserDeltaCode-*`
    1. The key will have the format `UserDeltaCode-{tenant-id}-v2` on Stable 1832 and later, or `UserDeltaCode-{tenant-id}` on Stable 1830 and earlier.
    1. Delete the key with, for example: `del UserDeltaCode-{tenant-id}-v2`

        ![Redis operations](media/issues-redis-clear.png)

The next time the web job runs, all the licensing information will be downloaded again
and it should be updated in the database.

## Daily `GraphHttp 400` exceptions for `getMicrosoft365CopilotCoworkUsageUserDetail`

**Affects** Stable builds 1833 to 1846 with the Copilot usage-report import (`GraphCopilotUsageReports`) switched on. **Fixed** in the next stable release after build 1846.

**Symptom.** Every daily Copilot usage-report run logs four exceptions in Application Insights, one for each URL the import tries:

```text
GraphHttp 400 GET …/getMicrosoft365CopilotCoworkUsageUserDetail(...)
Resource not found for the segment 'getMicrosoft365CopilotCoworkUsageUserDetail'.
```

The Copilot usage-report import log records the failure against the Cowork report (from Stable build 1843 as `Report not available: …`), so the Health page's Data section can show an error for it.

**Cause.** The function doesn't exist in Microsoft Graph. Microsoft's per-user Cowork usage report is only a page in the Microsoft 365 admin centre (**Copilot → Cowork → Usage**), with a CSV export, and has no API. `Resource not found for the segment` means Graph couldn't parse the address; it gives the same answer for any made-up function name. So despite the wording, `Report not available` never meant that the report hadn't reached your tenant yet.

**Impact.** None on your data. No Cowork usage-report row was ever imported on any tenant, so every Cowork figure in Copilot Adoption already came from the Copilot audit log. The `dbo.cowork_usage_user_activity_log` table is empty, and stays.

**Fix.** Upgrade. The release removes the Cowork import: the Copilot usage-report import runs only the three reports Graph provides, an unknown-function error from Graph is now reported as a failure rather than as "not available", and the Health page ignores the retired Cowork row in the import log. Copilot Adoption's Cowork figures are audit-only; see [Copilot Adoption Tool → Cowork comes from the Copilot audit log only](Copilot%20Adoption%20Tool#cowork-comes-from-the-copilot-audit-log-only).

**Optional clean-up after upgrading.** One runtime-state row is no longer read or written. In the solution storage account's `AnalyticsState` table, you can delete the row with PartitionKey `ImportSchedule` and RowKey `GraphCopilotUsageReportsLastImported:CoworkUsageUserDetail`. Leaving it does no harm.
