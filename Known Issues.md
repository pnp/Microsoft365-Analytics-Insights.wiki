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

**This no longer stops anyone signing in to the web portal.** From the release that fixes
[#670](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/670), signing in only asks
Entra ID for `openid`, `email` and `profile`. The delegated Microsoft Graph permissions
`Team.ReadBasic.All` and `ChannelMessage.Read.All` are only used by
[Teams deep analytics](Deployment%20Guidance#enable-deep-analytics-for-teams), and the portal asks
for them only when an administrator selects **Connect to Microsoft Teams** on
**Administration > Teams permissions**.

**On older builds** every sign-in asked for those two permissions, so a runtime app registration
without admin consent for them failed *every* sign-in with a server error page like this:

```text
[ApplicationException: Got error 'Response status code does not indicate success: 400 (Bad Request).' trying to get OAuth token from Azure AD.
Response body: '{"error":"invalid_grant","error_description":"AADSTS65001: The user or administrator has not consented to use the application with ID '...' named '...'. Send an interactive authorization request for this user and resource. ...","error_codes":[65001],...,"suberror":"consent_required",...}']
```

This catches out tenants that never use Teams deep analytics: the portal's sign-in succeeds at
Entra ID, then fails when the site asks for a token for permissions that were never granted. Upgrade
to fix it. Until you can, granting admin consent for the two delegated permissions (below) lets
people sign in again.

**On current builds you'll only see this error on the Teams permissions page**, after selecting
**Connect to Microsoft Teams**. The page says *Microsoft Teams isn't connected* and shows
`Microsoft Entra ID error code: AADSTS65001`. You stay signed in, and the rest of the portal is
unaffected. The web app also records a warning in Application Insights under the operation name
`Web Teams connection`, including Entra ID's full response (trace and correlation IDs included).

If you want Teams deep analytics, an Entra ID administrator needs to grant the permissions:

* First, check the delegated permissions are present on the runtime app registration (see
[Prerequisites > Delegated permissions](Prerequisites#delegated-permissions)).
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
of these permissions/scopes, which the web application requests from Entra ID:

* When anyone signs in: `openid`, `email`, `profile`
* Only when an administrator connects Microsoft Teams on the Teams permissions page:
  * `offline_access`
  * `Team.ReadBasic.All` - delegated
  * `ChannelMessage.Read.All` - delegated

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
force a full read of users again by deleting the delta token in Redis. First get your
delta code key:

You need your tenant ID to form the cache key used to store the value in this format:

`UserDeltaCode-$tenantGuid`

For example, "UserDeltaCode-ffcdb539-892e-4eef-94f6-0d9851c479ba".

![Graphical user interface, application Description automatically generated](media/known-issues-user-data-wont-refresh-correctly.png)

In Azure portal you can connect to the Redis console (or use your own connection).

Run `del $key` with the key name generated above.

Verify this worked by executing `keys *`.

## Unexpected Error Installing App Service Contents

App Service content is deployed through the SCM/Kudu endpoint over HTTPS. If this stage fails, check outbound HTTPS/proxy access to `https://<app-name>.scm.azurewebsites.net` and any App Service SCM access restrictions.

If the App Service was only partially configured, you can delete it and let the installer recreate it on the next run. The App Service is a compute container and holds no irreplaceable analytics data.

## Products/Licenses show internal names instead of friendly names

The products and licenses information stored internally in the solution needs to be
updated from time to time. This update is done when the solution gets updated, but
the information that is stored in the database does not get updated with it. In order
to update them the database information regarding licenses must be cleared and a
full sync of the users needs to be completed.

1. Clear the licenses information.
    Run the following statement in the database.

    ```sql
    TRUNCATE TABLE dbo.user_license_type_lookups
    DELETE FROM dbo.license_types
    ```

1. Force a full sync of the users.

    1. Open the redis console in the Azure portal.
    1. Run the following to get the delta token key: `keys *`
    1. The key will have the following format: UserDeltaCode-{tenant-id}
    1. Delete the key with: `del UserDeltaCode-{tenant-id}`

        ![Redis operations](media/issues-redis-clear.png)

The next time the web job runs, all the licensing information will be downloaded again
and it should be updated in the database.
