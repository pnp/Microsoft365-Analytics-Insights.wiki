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

Users are read from Microsoft Graph and then updated by Graph delta queries. If this is the first run after upgrading from a cache-backed release, see [Upgrading from a release that used Redis](Updating%20the%20solution#upgrading-from-a-release-that-used-redis) before treating the full read as a fault. If updates are not being applied correctly, force a full read of users by clearing the user import checkpoint.

Preferred method: open the portal and go to **Administration → User import**, then use **Clear checkpoint**. The page shows the backing `AnalyticsState` table, partition and row key it will clear.

Manual method: open the solution storage account in Azure Storage Explorer or the Azure portal's Storage browser, go to **Tables → `AnalyticsState`**, filter for `PartitionKey = UserImport`, and delete the row `UserDeltaCode-<tenant-id>-v2`. Use the tenant ID from your own deployment; for documentation examples use a placeholder such as `00000000-0000-0000-0000-000000000000`.

The next user import performs a full read and then writes a fresh delta checkpoint. This can take a few hours on a very large tenant, but existing users are updated rather than duplicated. Restarting the WebJob does not clear the persisted checkpoint.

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

    Use **Administration → User import → Clear checkpoint**, or delete `UserImport` / `UserDeltaCode-<tenant-id>-v2` from the `AnalyticsState` table in the solution storage account.

The next time the web job runs, all the licensing information will be downloaded again
and it should be updated in the database.
