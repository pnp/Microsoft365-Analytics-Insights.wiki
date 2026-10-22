## Guide topics

This entrypoint links to focused guides; detailed procedures, limitations and reference material are retained in the pages below.

- [Installer Configuration Workspace](Installer%20Configuration%20Workspace)

---

The following sections document the steps required to deploy the Microsoft 365 Advanced Analytics Engine solution components.

The deployment can be done automatically or manually - but installation is highly recommended to be done with the installer/control-panel application if possible.

First, go ahead and read the [prerequisites page](Prerequisites). Then come back here once you have understood them.

**Contents:** [Installer](#getting-the-installer) · [Configure components](#configure-solution-components) · [Automatic setup](#solution-installation--automatic-setup) · [Additional solutions](#additional-solutions) · [Further reading](#further-reading)

> **Current stable release: 1854 (Latest).** Customer ZIPs remain **Windows / .NET Framework 4.8**. The installer saves schema **3.4.0**; there are **no new EF migrations from 1852**. Use [Updating the solution](Updating%20the%20solution) for the exact starting-version path. `net10.demo` is a proof of concept, not the customer release.

> **Useful references while you configure:** the [Configuration reference](Configuration%20Reference) (every app setting and connection string) and the [Security & permissions model](Security%20Model) (how the runtime account authenticates and what it can access).

## Getting the installer

Solution assets are available on the GitHub Releases page: <https://github.com/pnp/Microsoft365-Analytics-Insights/releases>

This page contains the latest stable & testing builds.

The primary package you will need is the installer/control-panel application which is what installs the solution. The installer will install or update an install but can also test the readiness of the configuration loaded without making any changes.

Copy the Microsoft 365 Advanced Analytics Engine solution component build assets provided to a machine that complies with the installer machines prerequisites.

![Release and packages section in the released installer workspace, with synthetic settings](media/screenshots/installer-tab-sources.png)

To deploy via the installer, you need only download that which will then download the other assets automatically. The installer is in `ControlPanelApp`; download, extract and run `AnalyticsInstaller.exe` (note: it's called "Control Panel" as it was originally intended to do more than just install the solution).

If you are deploying manually or you're installing a specific build via the installer, you will need to download the assets manually:

Package | Description
-|-
AITrackerInstaller.zip|JavaScript + PowerShell to insert into SPO sites to track web-usage.
AppInsightsImporter.zip|This is the web-job binaries to import data from Application Insights
Office365ActivityImporter.zip|This is the web-job binaries to import activity from Microsoft 365.
Website.zip|The app service website contents including the Graph webhook endpoint for call tracking.

The installer can install a specific build if needed:

![Release and packages section with manually selected component archives from one build](media/installer-tab-sources-manual.png)

Unless otherwise requested, use **Latest stable (1854)**. The installer is a left-tree workspace: see [Installer Configuration Workspace](Installer%20Configuration%20Workspace) for the released section labels. Screenshots use synthetic configuration and are not proof of deployment.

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
App service & app service plan names | Names of App Service to create + plan. App Service name must be unique.
Azure cognitive services app (optional) | Endpoint + key
Automation Account name | Name of automation account to create.
Blob storage account name | Name of storage account to create. Must be unique.
Azure Service Bus | Connection string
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

1.  Runtime service account is created with permissions added and approved (see "**Prerequisite Permissions**").
2.  Azure service providers enabled (see "**Prerequisite Azure & Microsoft 365 Configuration**").
3.  HTTPS access to the App Service SCM endpoint and SQL port 1433 are open from the installer machine (see "**Prerequisite Firewall Rules**").
4.  Microsoft 365 reports anonymisation is **disabled** - <https://learn.microsoft.com/en-us/microsoft-365/troubleshoot/miscellaneous/reports-show-anonymous-user-name>
5.  **Recommended**: run a "test configuration" from installer before attempting any installation:


When no errors are seen here, there's a good chance the installer will work. Any errors should be reviewed before installing.

### Prepare the app registrations

Before running the installer, create and configure the two Entra ID app registrations (installer + runtime). This is a one-time setup. See **[App registrations setup](App%20Registrations%20Setup)**.

## Solution installation – Automatic Setup

>**Note**: Follow these steps using the installer application. For manual installation and creation of the required Azure resources, visit this page: [Install manually](Installation-–-Manual-Setup)

The first step is to set up the data collection.

There is an installer application to help setup everything, but it needs permissions in Entra ID to do so. If it doesn't work because of permissions or any other reason, the manual installation is the fallback method & explained too.

>**Important**: The installer account needs to be in the same tenant as Microsoft 365.

### Run the installer

Extract the complete control-panel ZIP to a dedicated local workspace and run `AnalyticsInstaller.exe`. If Windows blocks the downloaded file, first verify that the archive came from the intended official release and follow your organisation's application-control policy. Do not disable SmartScreen or other endpoint protection to run it. An approved administrator can review the downloaded file's **Properties → Unblock** where policy permits; see [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/).

### Verify resource group permissions

All the Azure resources will be created in a single resource group. We recommend pre-creating this resource group and assigning `owner` rights to the installer account for this group only.


The installer can also create the resource group if the installer account has the right permissions on the subscription.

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

Teams that have access given will be crawled next import cycle; usually 3-4 of hours later latest.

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
