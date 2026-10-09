# Uninstall

There is no fully automatic uninstallation process. Remove the solution in the order below.

> **Back up first.** Deleting the Azure resources **destroys the analytics SQL database and all collected data**. Take a backup (or export) of the database first if you may need the data.

## 1. Stop the importers

If keeping resources, disconnect optional delegated billing/Teams connections and disable prompt processing through the authorised portal first. Stopping importers halts future work, not requests already submitted to an AI service or historical records.

Stop the App Service (or at least its web-jobs) so no further data is imported while you tear things down. You can do this from the App Service in the Azure portal, or simply delete the resource group in step 3.

## 2. Remove the SharePoint web components

Only needed if you deployed the SharePoint web-tracking / SPFx components.

* Unregister the web-tracker from the deployed SharePoint sites. The simplest way is the installer: open the **SharePoint** tab, check the site list is the one you deployed to, and click **Remove AITracker**. It signs you in through your browser (same rights as the install — site collection administrator on each site) and removes the `SPOInsights` library and the tracking custom actions from every web.

  Alternatively, run the PowerShell:

  ```PowerShell
  .\InstallSPOInsightsTracker.PnP.ps1 -ConfigFileName "MyConfig.json" -UninstallOnly
  ```

  The configuration file is the same one created to deploy to the sites — see [Deploy AITracker via PowerShell](Manual%20Install%20Web%20Tracking%20and%20Config#deploy-aitracker-via-powershell).

* Uninstall the SPFx solution from the tenant App Catalog (this step is not automated):


## 3. Delete the Azure resources

Delete a group only if **dedicated to this solution**. A shared group may contain services that must remain; remove only reviewed solution resources instead, and preserve shared/bring-your-own AI backends and their other consumers.

Dedicated-group removal destroys the SQL data and Storage state/credentials (`AnalyticsState`), as well as hosting, monitoring, Automation and opted-in services. Protect/retain or erase backups according to policy: removing portal roles is not deletion of SQL/Storage copies.

Delete the resource group from the Azure portal (or `az group delete -n <resource-group>`).

## 4. Remove the Entra ID app registrations

If they are no longer needed elsewhere, delete the two Azure AD app registrations created for the solution (the **runtime** and **installer** service principals). See [Prerequisites → Solution service principals](Prerequisites#solution-service-principals).

There is normally no third app registration to remove: the SharePoint sign-in used Microsoft's built-in *SharePoint Online Management Shell* application. If you created your own app registration for it ([Legacy SPO web setup](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration)), delete that too.
