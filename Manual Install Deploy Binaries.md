> **Manual installation - stage 2 of 3.** Prev: [1. Azure resources](Manual%20Install%20Azure%20Resources) | [Overview](Installation-%E2%80%93-Manual-Setup) | Next: [3. Web tracking & config](Manual%20Install%20Web%20Tracking%20and%20Config)

## Initialise or upgrade the database first

Use the **matching `ControlPanelApp.zip` build's database upgrade** to apply EF migrations **and** SQL extensions before starting new importers. See [Forcing schema updates](SQL%20Upgrade%20Troubleshooting#forcing-schema-updates). For an existing database, back up first; never rerun a create script over it.

The [1852 three-script chain](Upgrade%20to%20Build%201852#exact-migration-and-manual-script-order) follows `LicenceHistory`. **1854 added no EF migrations from 1852**, but its binaries and reporting/maintenance SQL extensions still had to match. Legacy `Create DB.sql` is not a complete substitute for migration-owned objects or refreshed procedures. Optional historical repair SQL is separate maintenance, not a migration.

**Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768) and [PR #770](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/770)) adds four migrations after `202610080900001_AddPromptCategories`, each with a manual script attached to the release. Its importer needs the first two before it starts. The third deletes duplicate Teams meeting rows and needs planning on a large database. The fourth, `202610230900001_AddCopilotCostPreview`, only creates empty tables for the Copilot credit history preview. See [Upgrade to Stable 1856](Upgrade%20to%20the%20Next%20Release#stable-build-1856-upgrading-from-1854).

Pause both WebJobs and scheduled report/profiling loads while doing this. Keep them paused during content/configuration deployment, then verify and resume; uploading binaries alone is not a completed upgrade.

**Deploy the website's generated `Web.config` with it**, not only its DLLs. Since Stable 1857 it carries route-specific 16 KB query-string allowances for the Copilot investment and Copilot spend APIs; without them, IIS rejects a large user filter (`404.15`, query string too long) before the API can explain the problem. Deploying the whole `Website.zip`, as below, includes it.

## Standalone content-deployment script

The repository also provides [`deploy/Deploy-AppServiceContent.ps1`](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/dev/deploy/Deploy-AppServiceContent.ps1). Its updated behavior is **prospective until the Framework release is published**.

For website content it stops the main App Service through ARM, waits, uploads through SCM, and restores the original running/stopped state. Plan brief downtime. Supply **`-ResourceGroup`** and the correct **`-SubscriptionId`** (explicitly when relying on `-AccessToken` without az/Az); the script does not change your shared subscription context.

The management identity needs **`Microsoft.Web/sites/read`**, **`Microsoft.Web/sites/stop/action`** and **`Microsoft.Web/sites/start/action`**. Kudu publishing credentials/profile alone are insufficient; sign in with az/Az or supply the documented Azure management token privately. Keep the normal SCM separation so Kudu remains reachable while the main site is stopped.

If extraction fails part-way, a restart can leave mixed versions: resolve the failure and **rerun the same matching build**. Do not declare success because the upload was accepted. `-RunDbUpgrade` runs the schema/extensions as a triggered WebJob; review its sequence and keep continuous importers paused throughout.

## Publish the Website and WebJobs through Kudu

App Service accepts a single ZIP deployment through its SCM/Kudu endpoint over HTTPS. Build one package containing the website at the root and both continuous WebJobs under `app_data/jobs/continuous`.

Sign in to Azure CLI, select the target subscription, and run the following PowerShell from the directory containing `Website.zip`, `AppInsightsImporter.zip`, and `Office365ActivityImporter.zip`:

```powershell
$staging = Join-Path $PWD "AppServiceDeployment"
$webJobs = Join-Path $staging "app_data\jobs\continuous"
$extractRoot = Join-Path $PWD "AppServiceDeploymentSource"

Remove-Item $staging -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item $extractRoot -Recurse -Force -ErrorAction SilentlyContinue
New-Item $webJobs -ItemType Directory -Force | Out-Null
New-Item $extractRoot -ItemType Directory -Force | Out-Null

function Get-ComponentRoot([string]$zipPath, [string]$name) {
    $destination = Join-Path $extractRoot $name
    Expand-Archive $zipPath -DestinationPath $destination -Force
    $root = Get-Item $destination
    while ($root.GetFiles().Count -eq 0 -and $root.GetDirectories().Count -eq 1) {
        $root = $root.GetDirectories()[0]
    }
    return $root
}

$websiteRoot = Get-ComponentRoot .\Website.zip "Website"
Copy-Item "$($websiteRoot.FullName)\*" $staging -Recurse -Force

foreach ($webJobName in @("Office365ActivityImporter", "AppInsightsImporter")) {
    $webJobRoot = Get-ComponentRoot ".\$webJobName.zip" $webJobName
    $destination = Join-Path $webJobs $webJobName
    New-Item $destination -ItemType Directory -Force | Out-Null
    Copy-Item "$($webJobRoot.FullName)\*" $destination -Recurse -Force
}

$deploymentZip = Join-Path $PWD "AppServiceDeployment.zip"
Remove-Item $deploymentZip -Force -ErrorAction SilentlyContinue
Compress-Archive -Path "$staging\*" -DestinationPath $deploymentZip

az webapp deploy `
  --resource-group "<resource-group>" `
  --name "<app-name>" `
  --src-path $deploymentZip `
  --type zip
```

Before deployment, inspect the staging directory. Its important paths must be:

```text
AppServiceDeployment\
  <website files>
  app_data\
    jobs\
      continuous\
        Office365ActivityImporter\
          <web-job files>
        AppInsightsImporter\
          <web-job files>
```

Some release ZIP tools add an extra parent directory. If that happens, move the contents up so the structure matches the example before creating `AppServiceDeployment.zip`.

> **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)), `Office365ActivityImporter.zip` and `AppInsightsImporter.zip` each contain a `settings.job` file next to the importer's `.exe`. It makes the WebJob a singleton, so it runs on only one instance when the App Service is scaled out; see [Architecture & costs → Scaling out the App Service](Architecture%20and%20Costs#scaling-out-the-app-service). The script above copies it with everything else; if you build the package another way, keep `settings.job` in each WebJob's folder.

The deployment uses HTTPS/443 and does not require FTP credentials or passive FTP ports. Verify both continuous WebJobs appear in the App Service **WebJobs** blade.

Verify the website worked by visiting the app-service URL, after configuring the app service below. See [Verify](Verify) for how to verify the app-service.

## Configure App Service Connection Strings & App Settings

Finally, with everything prepared, we need to configure the app service with the same configuration used with the web-jobs before.

1. Configure settings for web-jobs.
    1. Open "configuration" section of app-service.
        1. Under "general settings" Make sure "always on" is enabled.


    2. Configure "environment variables" from the [Configuration inventory](Installation-%E2%80%93-Manual-Setup#configuration-inventory). 

In the App Service, open **Settings → Environment variables**, configure the documented **App settings** and **Connection strings**, then apply the change. Keep secret values out of screenshots and support messages. Use the [configuration inventory](Installation-%E2%80%93-Manual-Setup#configuration-inventory), not settings left by a portal template such as `WEBSITE_NODE_DEFAULT_VERSION`. See [App Service settings](https://learn.microsoft.com/en-us/azure/app-service/configure-common).

The app-service configuration is common for both web-jobs.

>**Note**: if you are using the installer with VNet integration enabled, the installer also adds the `WEBSITE_VNET_ROUTE_ALL=1` and `WEBSITE_DNS_SERVER=168.63.129.16` app settings. If you are configuring the app service manually behind a VNet with private endpoints, set these values yourself so the app service routes outbound traffic through the integration subnet and resolves the private DNS zones correctly.

---

**Next:** [Stage 3 - Web tracking and final configuration](Manual%20Install%20Web%20Tracking%20and%20Config).
