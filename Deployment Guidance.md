This page covers installing the solution with the installer, which is the recommended way. Prefer to do it by hand? See [Manual installation](Installation-%E2%80%93-Manual-Setup).

> **New to the solution?** [Getting started](Getting%20Started) walks through the whole process for a Copilot-focused deployment, step by step. Use this page for the detail behind each step.

Before you start, make sure the [prerequisites](Prerequisites) are in place: above all the two app registrations and their permissions, which usually take longest to agree.

<a id="guide-topics"></a>
**Contents:** [Installer](#getting-the-installer) · [Configure components](#configure-solution-components) · [Automatic setup](#solution-installation--automatic-setup) · [Additional solutions](#additional-solutions) · [Further reading](#further-reading)

> **Which release?** Use the [latest stable release](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/latest) unless you have been asked to test a specific build. The release packages run on **Windows / .NET Framework 4.8**. Upgrading an existing installation? Read [Updating the solution](Updating%20the%20solution) first: some releases change the database and need a maintenance window.

> **Useful references while you configure:** the [installer configuration workspace](Installer%20Configuration%20Workspace) (every section of the installer), the [Configuration reference](Configuration%20Reference) (every app setting and connection string) and the [Security & permissions model](Security%20Model) (how the runtime account authenticates and what it can access).
## Getting the installer

Download the solution from [GitHub Releases](https://github.com/pnp/Microsoft365-Analytics-Insights/releases), which has the latest stable and testing builds.

You only need **`ControlPanelApp.zip`**. It contains the installer, `AnalyticsInstaller.exe`, which is sometimes called the control panel because it was originally meant to do more than install. The installer downloads the other packages itself, and it can also test your configuration without changing anything. Copy it to a machine that meets the [installer machine prerequisites](Prerequisites#installer-machine).

![Release and packages section in the released installer workspace, with synthetic settings](media/screenshots/installer-tab-sources.png)

If you are deploying manually, or installing a specific build with the installer, download the packages yourself:

Package | Description
-|-
ControlPanelApp.zip|The installer, `AnalyticsInstaller.exe`.
AITrackerInstaller.zip|JavaScript + PowerShell to insert into SPO sites to track web-usage.
AppInsightsImporter.zip|This is the web-job binaries to import data from Application Insights
Office365ActivityImporter.zip|This is the web-job binaries to import activity from Microsoft 365.
Website.zip|The app service website contents including the Graph webhook endpoint for call tracking.

The installer can install a specific build if needed:

![Release and packages section with manually selected component archives from one build](media/installer-tab-sources-manual.png)

Unless you've been asked to test a specific build, use **Latest stable**. The installer is a left-tree workspace: see [Installer Configuration Workspace](Installer%20Configuration%20Workspace) for the released section labels. Screenshots use synthetic configuration and are not proof of deployment.

### Configuration Settings

Before being able to run the installation process either manually or automatically, the following information is needed.

Entra ID | Description
-|-
Installation service principal credentials | The service principal used by the installer/control-panel to create Azure resources.
Run-time service principal credentials | The service principal used by the runtime web-job to import Microsoft 365 activity & Graph data.

Azure | Description
-|-
Resource group name | The target resource group for all Azure resources created.
Azure location | Region to create resources in.
Subscription details | The ID + Name of the subscription to be used. Can be autodetected if installer account has permissions to read Azure subscriptions.
Tags | Some organizations need to create resources with tags.
Application Insights name | Name of resource to create.
App service & app service plan names | Names of the App Service to create, and of its plan. The App Service name must be unique. **Since Stable 1859** ([PR #828](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/828)), the plan name applies to a new web app only: the installer puts it on the plan with that name, and creates the plan if needed. An existing web app stays on the plan it runs on, whatever plan name you configure. Earlier installers ignored the plan name and named the plan after the web app. If the installer creates the configured plan while a plan named after the web app is also in the resource group, it warns you, so that you can delete that plan if it no longer hosts anything.
Azure AI Language (optional) | Name of the resource to create, if you want sentiment, language and keyword detection.
Automation account name | Name of the account to create. Only used when the **Usage reports** import is on.
Storage account name | Name of the storage account to create. Must be unique.
Service Bus namespace (optional) | Name of the namespace to create. Only needed for the Teams calls import.
SQL Server name, admin username and password | Configuration for the database server to create. Must be a unique name.
SQL Database name | Name of the database to create on the SQL Server.

SharePoint | Description
-|-
Site collection URLs | Where to deploy the tracking script & enable activity tracking. One URL per line.
App catalog URL | Site collection of app catalogue for tenant.
SharePoint sign-in | The installer opens your browser once so you can sign in. Use an account that is a SharePoint administrator **and** a site collection administrator on each of the supplied site collections. No password is stored, and no app registration is needed.
Sign-in app ID | **Optional.** Only for tenants that block the built-in SharePoint Online Management Shell app — see [Legacy SPO web setup](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration). If set, **Sign-in tenant** is required too.

## Configure solution components

There are two methods to deploy the solution: automatic via the control-panel application, and manually. If you are using the control-panel/installer automatic method (recommended), you need an installation service principal.

**Express version:**

If you just want a quick overview of the installation process:

1.  Register an application in Entra ID to install solution with.
2.  Register an application in Entra ID to read Microsoft 365 activity data.
3.  Setup solution dependencies:
    1.  **Via the installer** – recommended as it automates many parts of the solution setup.
    2.  **Manually** – fallback for if the installer route isn't an option.
        1.  Create Azure resources & configure app service with corresponding keys.
        2.  Upload web-jobs.
        3.  (Optional) Install SharePoint extension application.
        4.  (Optional) Run PowerShell to staple AITracker.js to site collections.
4.  Verify success: data is flowing & web-jobs are running continuously.

**Pre-Flight Checklist**:

Before installing, please check the following is verified:

1.  The runtime app has the permissions you need, and an administrator has granted admin consent (see [Permissions](Prerequisites#permissions)).
2.  The resource providers are registered on the subscription (see [Tenant & subscription configuration](Prerequisites#tenant--subscription-configuration)).
3.  The installer machine can reach Microsoft Entra ID, Azure Resource Manager, the key vault and the App Service SCM endpoint over HTTPS, and Azure SQL on port 1433. With **Latest stable** selected it also needs GitHub's release downloads (see [Network & firewall rules](Prerequisites#network--firewall-rules)).
4.  If you import usage reports, concealed names are switched off in Microsoft 365 reports (see [Tenant & subscription configuration](Prerequisites#tenant--subscription-configuration)).
5.  **Recommended**: run **Test Configuration** in the installer's **Review & deploy** section before installing anything. It makes no changes.

When it reports no errors, there's a good chance the installation will work. Review any error before installing.

### Prepare the app registrations

Before running the installer, create and configure the two Entra ID app registrations (installer + runtime). This is a one-time setup. See **[App registrations setup](App%20Registrations%20Setup)**.

The installer doesn't give you access to **Administration → Service health**. [Create and assign portal roles in Entra](Portal%20Permissions) on the runtime app, including `Portal.Administration` for the operator who will verify the deployment.

## Solution installation – Automatic Setup

>**Note**: Follow these steps using the installer application. For manual installation and creation of the required Azure resources, visit this page: [Install manually](Installation-–-Manual-Setup)

The first step is to set up the data collection.

There is an installer application to help setup everything, but it needs permissions in Entra ID to do so. If it doesn't work because of permissions or any other reason, the manual installation is the fallback method & explained too.

>**Important**: The installer account needs to be in the same tenant as Microsoft 365.

### Run the installer

Extract the complete control-panel ZIP to a dedicated local workspace and run `AnalyticsInstaller.exe`. If Windows blocks the downloaded file, first verify that the archive came from the intended official release and follow your organisation's application-control policy. Do not disable SmartScreen or other endpoint protection to run it. An approved administrator can review the downloaded file's **Properties → Unblock** where policy permits; see [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/).

**Save your configuration** with **File → Save Configuration**, so that you don't have to enter everything again. The file holds the SQL administrator password and both app registrations' client secrets, encrypted with a password you choose. **Since Stable 1859** ([PR #835](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/835)), saving converts those secrets to a stronger format that installers from 1857 and earlier can't read. The first save over an older file keeps a byte-for-byte `<name>.v1-backup.json` copy beside it, which they can still open; delete it once you no longer need to go back to an older installer, because it holds the secrets under the old, weaker encryption. See [Installer configuration workspace → Saved secrets and older installers](Installer%20Configuration%20Workspace#saved-secrets-and-older-installers-schema-360).

> **Cancelling isn't a rollback.** From Stable 1857 you can cancel a running installation or update, but anything already changed in Azure stays changed. If you cancel after the WebJobs were stopped, they can stay stopped even though the website restarted: check them in the App Service and restart them, or run the update again.

### Verify resource group permissions

All the Azure resources will be created in a single resource group. We recommend pre-creating this resource group and assigning `owner` rights to the installer account for this group only.


The installer can also create the resource group if the installer account has the right permissions on the subscription.

From Stable 1859 the installer deploys the website and WebJobs through Kudu with its own Microsoft Entra token, so the installer account needs `Microsoft.Web/sites/publish/Action` on the web app. Owner, or Contributor, on the resource group includes it. See [Prerequisites → Installer service principal](Prerequisites#installer-service-principal).

### Re-running the installer on an existing deployment

**Since Stable 1859** ([PR #828](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/828)), a re-run changes only what the installer manages, and keeps the hardening you applied yourself:

- **Kudu with an Entra token.** Content deployment and the WebJob health check call Kudu with the installer account's Microsoft Entra token, so the installer **no longer turns SCM basic authentication back on**, and works where policy forbids it. It uses the site's basic publishing credentials only when Kudu refuses the token and basic authentication is still on.
- **Updates by PATCH.** When the installer changes an existing SQL server, web app or Azure AI Language account, it sends only what changes. Settings it doesn't manage, tags included, are no longer reset.
- **TLS is only ever raised.** A resource you set to TLS 1.3 stays at 1.3. A minimum below 1.2, or none, is raised to 1.2: a SQL server with no minimum TLS version is raised to 1.2, so clients that only support TLS 1.0 or 1.1 lose access to it.
- **Runtime roles on each resource.** The runtime account's data-plane roles are assigned on the resources it uses, not on the resource group, and Reader stays on the resource group. On an existing deployment the older resource-group assignments are **not removed**: each run warns about them, with the command that removes them. See [Runtime permissions → Azure RBAC roles](Runtime%20Permissions#azure-rbac-roles-data-plane).
- **App Service plan name.** The configured plan name applies when the installer creates the web app. An existing web app stays on its plan, and a plan in another resource group is used as it is, without the installer's tags.
- **Key Vault and SQL firewall.** An existing key vault keeps its firewall bypass setting. A SQL server the installer creates gets the *Allow Azure services* exception (`AllowAllWindowsAzureIps`). If you removed it from an existing server, a re-run leaves it removed while the App Service has another way to reach SQL: firewall rules that cover all of its outbound IP addresses, VNet integration into a subnet the server has a virtual network rule for, or VNet integration and an approved private endpoint on the server. Without one of those, the installer adds the exception back, with a warning that says how to keep it removed. The installer checks only how the App Service reaches SQL, not how the Automation runbooks do: they run in Azure unless you use a Hybrid Worker. If you removed the exception on a public deployment, check those runbooks' next job output.

Earlier installers reset settings they didn't manage when they updated a resource, put a resource set to TLS 1.3 back to 1.2, and turned SCM basic authentication back on to deploy.

### If the installer can't download the release

> **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #867](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/867)). Installers before 1860 download the five packages all at once, hold each one in memory, and give each one 100 seconds in all. On a slow link the run ends with `FATAL: Unexpected error of type 'TaskCanceledException'`, which names no package: run the 1860 installer or later, or [download the packages yourself](#getting-the-installer) and choose **Local downloads** instead.

With **Release & packages** set to **Latest stable release on GitHub**, the installer, from 1860:

- downloads the packages two at a time, straight to disk, with no overall time limit: a download that keeps receiving data carries on however long it takes;
- gives up on a package when **no data arrives for 2 minutes**, or when you cancel;
- checks every package against the SHA-256 that the release build published in the release's `release-manifest.json`, before anything is run or deployed; and
- refuses a release that has no `release-manifest.json`, before it downloads any package.

Installing from **Local downloads** is unchanged: the installer doesn't check those files.

A package that fails is deleted, and the installation stops with one message that gives each failed package's reason:

```text
Could not download 1 of 5 packages of GitHub release '<release>': <reason>. Retry, or download the release ZIPs manually and install from local files instead.
```

| Message | What it means | What to do |
|---|---|---|
| `'<package>' timed out: no data arrived for 2 minutes (<n> MB received)` | The download stopped: nothing arrived from GitHub for 2 minutes. A slow download that keeps moving doesn't fail this way. | Retry. If it happens again, something on the way to GitHub, such as a proxy, VPN or firewall, is probably dropping the connection: check that the installer machine can download from GitHub's release-asset host ([network rules](Prerequisites#from-the-installer-machine)), or [download the packages](#getting-the-installer) through an approved route and choose **Local downloads**. |
| `'<package>' is not the file the release build published: its SHA-256 is <hash>, and release-manifest.json says <hash>. It was deleted without being run or deployed. If this happens again, something between this machine and GitHub is changing the download` | The file that arrived isn't the one the release build published. It was deleted, and nothing was run or deployed. | Retry once. If it happens again, something on the network path, such as a proxy or content filter, is changing or replacing the download: ask your network team. Don't install copies that came through the same path. |
| `GitHub release '<release>' has no release-manifest.json, which holds the SHA-256 of each package, so its packages can't be verified. The installer won't run or deploy packages it can't check against the hashes the release build published. Retry, or download the release ZIPs manually and install from local files instead.` | The latest release was published without the file that lists its packages' hashes, so the installer won't use its packages. It downloads none of them. | Report it as a [GitHub issue](https://github.com/pnp/Microsoft365-Analytics-Insights/issues). To install in the meantime, download the release's ZIPs yourself and choose **Local downloads**. |

A package GitHub refuses fails with `'<package>' failed: GitHub answered <code> (<reason>)`. The other refusals about `release-manifest.json`, for a manifest with no SHA-256 for one of the packages, or one that can't be downloaded within 100 seconds or read, end with the same *The installer won't run or deploy packages it can't check against the hashes the release build published.* Retry, and report it if it persists.

**Checking ZIPs you downloaded yourself.** The installer doesn't check packages you install from **Local downloads**. To check one, compare its SHA-256 with the `sha256` that the release's `release-manifest.json` lists for it, for example with PowerShell's `Get-FileHash .\Website.zip -Algorithm SHA256`.

## Additional solutions

Once the analytics engine has been installed, you can choose to enable some additional features listed here. These are optional and your requirements will vary depending on how you want to use the whole solution.

### Enable Deep Analytics for Teams

On the administration website is also where you can give analytics deeper access to Teams content; specifically channel chat.

**Important**: for enabled sites, chat content is read but never stored – just metadata for channel chat including:

-   Languages used
-   Sentiment analysis (positive vs negative).
-   Keywords.

In order to do this though, a user has to give analytics access to each Team proactively. That needs:

-   the optional **delegated** Microsoft Graph permissions `Team.ReadBasic.All` and `ChannelMessage.Read.All` on the runtime app registration, with admin consent;
-   the portal's **Administration** permission (`Portal.Administration` app role) for whoever does it; and
-   **Connect to Microsoft Teams**, which the **Administration → Teams permissions** page offers when it has no Graph access for you yet.

See [Portal permissions → Teams deep analytics](Portal%20Permission%20Verification#teams-deep-analytics-delegated-graph-permissions). After upgrading from a build before 1846, authorise each Team again: authorisations were kept in Redis, which is no longer used, and were not carried over.

1. Open **Administration > Teams permissions** in the web portal.
2. If the page asks, select **Connect to Microsoft Teams**. The portal takes you to Microsoft Entra ID for the delegated `Team.ReadBasic.All` and `ChannelMessage.Read.All` permissions and straight back to the page — without a prompt, once an administrator has granted consent. Signing in to the portal doesn't ask for these, so only this page needs them.
3. Select the Teams to authorise, then **Save Changes**.

If the page says **Microsoft Teams isn't connected**, it says why, and shows Entra ID's error code. Most often an administrator hasn't yet granted admin consent for the delegated permissions on the runtime app registration — see [Known Issues → AADSTS65001](Known%20Issues#aadsts65001-the-user-or-administrator-has-not-consented-to-use-the-application-with-id) and [Prerequisites → Delegated permissions](Runtime%20Permissions#delegated-permissions-optional).


Note: the page can take a few seconds to load the 1st time.

Teams you authorise are crawled by the next Teams import. That runs on every import cycle by default, or once a day with the Balanced and Gentle [tuning presets](Importer%20Tuning%20Reference).

### Enable Access to Yammer

The legacy per-message Yammer crawl and `/yammerauth` workflow are **retired** in current builds. Do not add obsolete grants or try to store a legacy export token. Viva Engage usage reports use the normal Graph **`GraphUsageReports` / `Reports.Read.All`** path and are unaffected; see [collected data](Data%20Collection#viva-engage-yammer-usage).

### Enable Activity and Usage Analytics extensions

There is an extension where you can enable enhanced user activity analytics capabilities to the solution, so you can report on aggregate usage stats per demographic like "job title", "department" etc.

This gives the ability to split the data by demographic and see which workloads and Microsoft 365 capabilities aren't being harnessed at a much more granular level than standard reports.

Enabling this extension will provision additional tables in the SQL database. There are two Power BI reports that use these extra tables to give you these statistics.


Review the instructions here to setup the analytics extensions: [Set up analytics](Analytics)

## Further reading

- [Verify the deployment](Verify)
- [Troubleshooting](Troubleshooting)
- [Known issues](Known%20Issues)
- [Database Schema](Database%20Schema)
