There is no fully automatic uninstallation process. Remove the solution in the order below.

> **Back up first.** Deleting the Azure resources **destroys the analytics SQL database and all collected data**. Take a backup (or export) of the database first if you may need the data. See [Backing up and restoring](Updating%20the%20solution#backing-up-and-restoring) for what else holds state.

## 1. Stop the importers

If keeping resources, disconnect optional delegated billing/Teams connections and disable prompt processing through the authorised portal first. Stopping importers halts future work, not requests already submitted to an AI service or historical records.

Stop the App Service (or at least its web-jobs) so no further data is imported while you tear things down. You can do this from the App Service in the Azure portal, or simply delete the resource group in step 3.

## 2. Remove the SharePoint web components

Only needed if you deployed the SharePoint web-tracking / SPFx components.

* Unregister the web-tracker from the deployed SharePoint sites with the installer: open the **SharePoint** section, check the site list is the one you deployed to, and click **Remove AITracker**. It signs you in through your browser (same rights as the install — site collection administrator on each site) and removes the `SPOInsights` library and the tracking custom actions from every web.

  > **Don't rely on the PowerShell alternative.** `.\InstallSPOInsightsTracker.PnP.ps1 -ConfigFileName "MyConfig.json" -UninstallOnly` never signs in to the target sites. In a fresh PowerShell session it removes nothing, yet still ends with *AITracker.js uninstalled from all site-collections and sub-sites!*; in a session that is already connected to a site, it works on that site instead of each listed one. Use the installer until the script is fixed.

  Then **check each site**: the `SPOInsights` library is gone, and on any of its pages the browser's developer console (F12) shows no `SPOInsights` messages.

* Remove the SPFx solution, `spoinsights-modern-ui-aitracker.sppkg`, from the tenant app catalog; the installer doesn't do this. Also open the app catalog site's **Site contents → Tenant Wide Extensions** list and delete any `AiTrackerModern` entry that is still there: builds before 1850 created one.

## 3. Delete the Azure resources

Delete a group only if **dedicated to this solution**. A shared group may contain services that must remain; remove only reviewed solution resources instead, and preserve shared/bring-your-own AI backends and their other consumers.

Dedicated-group removal destroys the SQL data and Storage state/credentials (`AnalyticsState`), as well as hosting, monitoring, Automation and opted-in services. Protect/retain or erase backups according to policy: removing portal roles is not deletion of SQL/Storage copies.

Delete the resource group from the Azure portal (or `az group delete -n <resource-group>`).

Key Vault, and Azure AI resources too, are soft-deleted rather than removed at once, so their names stay reserved for a while. Purge them if you need to reuse the names and your policy allows it.

## 4. Remove the Entra ID app registrations

If they are no longer needed elsewhere, delete the two Entra ID app registrations created for the solution (the **runtime** and **installer** service principals). See [Prerequisites → Solution service principals](Prerequisites#solution-service-principals).

There is normally no third app registration to remove: the SharePoint sign-in used Microsoft's built-in *SharePoint Online Management Shell* application. If you created your own app registration for it ([Legacy SPO web setup](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration)), or one for PnP PowerShell to deploy the tracker by script, delete that too.

## 5. Clean up what lives outside the resource group

Deleting the resource group doesn't remove these. Once the app registrations are deleted they no longer give anyone access, but they stay behind as orphaned entries; if you keep an app registration because something else uses it, remove the grants it no longer needs:

* the installer app's **Reader** role on the subscription;
* the runtime app's Power Platform role and any **Cost Management Reader** assignments, if you set up [agent costs](Agent%20Costs);
* the Teams application access policy, if you set up [meeting enrichment](Copilot#meeting-enrichment-also-needs-a-teams-application-access-policy);
* any Exchange Online restriction you created for the sent-email import's `Mail.Read`.

Finally, delete the saved installer configuration file, which holds the solution's secrets in encrypted form, and any `<name>.v1-backup.json` copy that the 1859 installer or a later one left beside it, then retire the password.
