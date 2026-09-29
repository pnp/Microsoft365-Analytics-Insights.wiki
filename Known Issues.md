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

If you see this message on logging into the app-service website, you may need to
consent to the Graph permissions still or if the delegated permission are incorrect.

* First, check all the permissions are present – both application & delegated (see
[Prerequisites > Permissions](Prerequisites#permissions)).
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

* Try accessing the app-service again with a browser "private/incognito" mode. Each
test should be done this way.
* Failing all these, try revoking the Graph permissions of the runtime application and
consenting again either from Azure AD portal or the URL above.

    ![Graphical user interface, application Description automatically generated](media/known-issues-aadsts65001-the-user-or-administrator-has-not-consented-to-u-2.png)

    ...and then:

    ![Table Description automatically generated](media/known-issues-table-description-automatically-generated.png)

Still not working? Check there are no enterprise application policies that block any
of these permissions/scopes, which are requested by the web-application from Azure AD:

* openid
* email
* profile
* offline_access
* Team.ReadBasic.All - delegated
* ChannelMessage.Read.All - delegated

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
