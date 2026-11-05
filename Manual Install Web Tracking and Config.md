> **Manual installation - stage 3 of 3.** Prev: [2. Deploy the binaries](Manual%20Install%20Deploy%20Binaries) | [Overview](Installation-%E2%80%93-Manual-Setup)

## Deploy AITracker

Once Application Insights is setup & we have the AITrackerInstaller source, we need to deploy the Microsoft 365 Advanced Analytics Engine `AITracker.js` file to the SharePoint Online sites we want to track users on.

There are two ways to do this:

* **Recommended — use the installer.** Even in an otherwise manual deployment, the **SharePoint** workspace section handles browser sign-in, SPFx upload/tenant deployment and AITracker activation on the listed site collections. See [Installer workspace → SharePoint](Installer%20Configuration%20Workspace#sharepoint-advanced-analytics--insights-only).
* **PowerShell** — for **SharePoint Server on-premises**, or to script deployment to new site collections later.

>**Note**: this method can also be used later to automate the deployment to new SharePoint Online sites.

### Deploy AITracker via PowerShell

Download `AITrackerInstaller.zip` from the release on [GitHub Releases](https://github.com/pnp/Microsoft365-Analytics-Insights/releases), and extract it to your PC if you don’t have it already.

**Before you start**, the SharePoint Online script needs:

* **PowerShell 7 or later.** It refuses to run on Windows PowerShell 5.1.
* The **PnP.PowerShell** module. The script installs it for the current user if it's missing.
* **An Entra ID app registration for PnP PowerShell to sign you in with.** Since September 2024 PnP PowerShell no longer provides a shared app, so you have to register your own and put its client ID in `PnPsClientId` (below). PnP's guide, [Register an Entra ID application to use with PnP PowerShell](https://pnp.github.io/powershell/articles/registerapplication.html), covers the interactive-login registration this script uses. This is a delegated sign-in app for the person running the script: it is separate from the solution's runtime and installer apps, and from the Microsoft app the installer's own SharePoint sign-in uses. Grant it only the SharePoint permissions your organisation approves for this.
* An account that is a site collection administrator on each target site.

1. Open the Microsoft 365 Advanced Analytics Engine build folder, then "Scripts.AITrackerInstaller".
2. Create/edit the install json config file used by the PowerShell install script (DevConfig.json for example – edit or create your own).
3. Change the mandatory values in your new configuration file. The script stops with a `FATAL ERROR` naming the setting if one of them is missing:
    1. **TargetSites** – a JSon array of the root sites (all sub-sites will be included automatically) to deploy to. **Important** – URL is the root-site URL only, with no trailing backslashes or pages/lists. See example config files shipped with the script.
    2. **ApplicationInsightsConnectionString** – the Application Insights **connection string**, from the resource's **Overview** page (see `NewConfig.json` in the package). Without it the script stops with `FATAL ERROR: No property value with name 'ApplicationInsightsConnectionString'`. Only the on-premises script, `InstallSPOInsightsTracker-OnPrem.ps1`, still takes an instrumentation key, as **ApplicationInsightsKey**.
    3. **PnPsClientId** – the client ID of the PnP PowerShell app registration above. It is **empty** in the shipped `NewConfig.json`, and the script stops with `FATAL ERROR: No property value with name 'PnPsClientId'` until you fill it in.
    4. **SolutionWebsiteBaseUrl** – your web portal's root URL, for example `https://contosoanalytics.azurewebsites.net/`.
    5. The other keys can be changed if desired but aren’t critical.
4. Run the script for your target, passing the config filename as a parameter:

    ```PowerShell
    .\InstallSPOInsightsTracker.PnP.ps1 -ConfigFileName "MyConfig.json"
    ```

    * `InstallSPOInsightsTracker.PnP.ps1` — **SharePoint Online.** Signs you in interactively to each target site with the `PnPsClientId` app (`Connect-PnPOnline -Interactive`), so no username is read from the configuration file, and it works with MFA.
    * `InstallSPOInsightsTracker-OnPrem.ps1` — for SharePoint Server on-premises.

>**Note**: you may need to unblock the script for it to run:

After verifying the script's official source, review **Properties → Unblock** under your organisation's execution policy. See [Unblock-File](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/unblock-file); do not disable endpoint protection.

AITracker uploads results to Application Insights to track "page views" and "custom events", containing the time the users spent on the previous page. Accurate time-tracking for users on pages is not standard Application Insights functionality.

When it works, the script reports that `AITracker.js` was uploaded to the site-collection root and that referencing custom-actions were inserted in all sub-sites.

> The older `InstallSPOInsightsTracker.ps1` script (username + password, with a saved `SecureString.txt`) is retained but **will fail against SharePoint Online**, which no longer accepts basic authentication. Its full walkthrough and sample output are preserved on [Legacy SPO web setup](Legacy%20SPO%20Web%20Setup#legacy-deploy-aitracker-via-powershell).

## Deploy Modern UI Extension to App Catalog

In order that modern sites load the AITracker too, we have a SharePoint Framework (SPFx) Extension that needs to be deployed to the SharePoint app catalogue.

Upload `spoinsights-modern-ui-aitracker.sppkg` to the tenant app catalog and review the package's deployment prompt. Select the tenant-wide availability option required by the package, then deploy. **Availability is not tracking activation**: the deployment PowerShell activates the extension only on the selected sites. Confirm that target list before running it. See [deploy an SPFx solution](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/web-parts/get-started/serve-your-web-part-in-a-sharepoint-page).

Verify the extension is loaded once you’ve run the PowerShell/installer by checking the JavaScript console on a SharePoint site page:


Messages from this solution can be seen in the JavaScript console in sites where the PowerShell has added the tracker, prefixed with "SPOInsights ModernUI".

On a site not targeted by the PowerShell/installer stage, you will see no messages of this type.

> **Since Stable 1859** ([PR #810](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/810)): AITracker 1.6.4 and later (Stable 1859 ships 1.6.5) collect nothing while a modern page shows a site collection that the extension isn't enabled on. SharePoint moves between site collections without reloading the page, so a tracker started on a tracked site stays loaded; it now sends no clicks, page views or page exits from the untracked site, and the time spent there isn't added to the time on the page left. The console says *Not on a tracked site, so nothing is tracked until SharePoint shows a page of one*, and *On a tracked site again* on return. Classic pages behave as before.

## Configure Reply URLs for Azure AD Runtime Application

Part of the solution is an ASP.NET web portal that people sign in to with Entra ID. So that sign-in works, the runtime app registration needs the portal's reply URL.

> For the full walkthrough — exact URL format, token settings, multiple environments and troubleshooting — see **[Runtime app reply URLs](Runtime%20App%20Reply%20URLs)**.

On the runtime app registration's **Authentication** page, add a **Web** redirect URI that matches the root address of your App Service exactly, over HTTPS and with a trailing slash, for example `https://contosoanalytics.azurewebsites.net/`. It must also match the `WebAppURL` app setting.

**Important:** enable **ID tokens** for hybrid sign-in. Access-token implicit grant is not required for the server-side code redemption used by optional connections. If enabling billing, also register its separate `/signin-agent-costs` **Web** callback, and for the Copilot credit history preview, `/copilot-cost/callback`; keep the root URI. Use [Runtime App Reply URLs](Runtime%20App%20Reply%20URLs) for the exact platform, URI and validation procedure.

See below to check if these settings are correct & valid.

## Configure Portal App Roles

From Stable build 1846, the web portal's **Administration** area needs the `Portal.Administration` app role, and data about individual people needs `Portal.SeePII`. Create both roles on the runtime app registration and assign them to the people who will use the portal — nobody holds them until you do. You can also limit who may sign in to the portal at all.

> For the steps — role values, assigning users and groups, restricting sign-in and troubleshooting — see **[Portal permissions](Portal%20Permissions)**.

## Configure Filtered URLs

All SharePoint data for any import is ignored if it’s outside the scope of the `org_urls` table in the SQL database.

For this synthetic example, configure these two rows:

| `url_base` | `exact_match` |
|---|---|
| `https://contoso.sharepoint.com/` | `True` |
| `https://contoso.sharepoint.com/sites/Comms/` | `False` |

For URL scope use **`dbo.org_urls.url_base`** and **`exact_match`**. The synthetic rows above illustrate matching, not a recommendation to import every site.

"Exact match" is used to limit URLs accepted as only that site-collection, rather than a "starts-with" filter.

With the above table contents, valid & imported URLs would be:

* <https://contoso.sharepoint.com/sites/Comms/SitePages/Home.aspx>
* <https://contoso.sharepoint.com/sites/Comms/subsite1/SitePages/MyInfo.aspx>
* <https://contoso.sharepoint.com/SitePages/Intranet.aspx>
* <https://contoso.sharepoint.com/Documents/Welcome.docx>

Ignored URLs would be:

* <https://contoso.sharepoint.com/sites/HR/Intranet.aspx> (root site demands exact match).

If you’re not seeing data from any given site, ensure that there’s an entry in this table for that root site-collection URL.

---

 Manual installation complete. Now [verify the deployment](Verify).
