# Deployment Guidance

The following sections document the steps required to deploy the Microsoft 365 Advanced Analytics Engine solution components.

The deployment can be done automatically or manually - but installation is highly recommended to be done with the installer/control-panel application if possible.

First, go ahead and read the [prerequisites page](Prerequisites). Then come back here once you have understood them.

**Contents:** [Installer](#getting-the-installer) · [Configure components](#configure-solution-components) · [Automatic setup](#solution-installation--automatic-setup) · [Additional solutions](#additional-solutions) · [Further reading](#further-reading)

> **Upcoming Framework release:** follow the [1850-to-next upgrade checklist](Updating%20the%20solution#upcoming-framework-release-after-stable-build-1850). Hosting remains Windows/.NET Framework 4.8; new services default off and the target installer saves schema 3.2.0.

> **Useful references while you configure:** the [Configuration reference](Configuration%20Reference) (every app setting and connection string) and the [Security & permissions model](Security%20Model) (how the runtime account authenticates and what it can access).

## Getting the installer

Solution assets are available on the GitHub Releases page: <https://github.com/pnp/Microsoft365-Analytics-Insights/releases>

This page contains the latest stable & testing builds.

The primary package you will need is the installer/control-panel application which is what installs the solution. The installer will install or update an install but can also test the readiness of the configuration loaded without making any changes.

Copy the Microsoft 365 Advanced Analytics Engine solution component build assets provided to a machine that complies with the installer machines prerequisites.

![Sources tab in the installer](media/screenshots/installer-tab-sources.png)

To deploy via the installer, you need only download that which will then download the other assets automatically. The installer is in `ControlPanelApp`; download, extract and run `AnalyticsInstaller.exe` (note: it's called "Control Panel" as it was originally intended to do more than just install the solution).

If you are deploying manually or you're installing a specific build via the installer, you will need to download the assets manually:

Package | Description
-|-
AITrackerInstaller.zip|JavaScript + PowerShell to insert into SPO sites to track web-usage.
AppInsightsImporter.zip|This is the web-job binaries to import data from Application Insights
Office365ActivityImporter.zip|This is the web-job binaries to import activity from Microsoft 365.
Website.zip|The app service website contents including the Graph webhook endpoint for call tracking.

The installer can install a specific build if needed:

![Sources tab in the installer](media/installer-tab-sources-manual.png)

Unless otherwise requested, we recommend installing the latest stable build.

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

Extract the control panel application & run `AnalyticsInstaller.exe`. You may be interrupted by Windows SmartScreen:

![Windows SmartScreen](media/deployment-guidance-windows-smartscreen.png)

Click "more info" and then "run anyway". If you don't have that option, you need to configure Windows Defender SmartScreen to only warn (the default Windows setting).

### Verify resource group permissions

All the Azure resources will be created in a single resource group. We recommend pre-creating this resource group and assigning `owner` rights to the installer account for this group only.


The installer can also create the resource group if the installer account has the right permissions on the subscription.

### Fill in installer fields

Next, we need to fill out the remaining configuration. Trying to save the configuration will tell you if there's any validation errors/missing data.

> Screenshots illustrate older generic layouts, not the exact current form. **Redis/per-user Teams app tracking are removed**, and upcoming AI controls have their own Azure AI tab. Follow written current settings and your build's release notes, not every old field pictured.

#### Targets

Pick the data-sources you wish to import:

![Targets tab - Advanced Analytics](media/screenshots/installer-tab-targets.png)

Later, you can also reconfigure which sources to include or ignore.

#### Credentials

At this point you should have both service accounts filled out in the installer from the above configuration.

![Credentials tab](media/screenshots/installer-tab-credentials.png)

#### Azure Configuration

The resource group needs to be the same name as the group we created previously (or not if we wish the installer to try and create the group).

![Azure Config tab](media/screenshots/installer-tab-azure-config.png)

Make sure a subscription is selected. The refresh button will use the supplied installer account details to try and refresh this. If it fails, you can enter the details manually.

The performance tier configuration gives you a chance to configure an initial pricing tier for the environment. This only applies for resources created for the 1st time (if Azure resources are found already the performance settings are left untouched) and are the general recommendations for each type of environment.

Later, we highly recommend tuning the performance tier to your specific needs.

#### Azure PaaS

The following resources use Azure service endpoint hostnames and need names that are unique within their Azure DNS namespace:

- Key vault
- Storage
- SQL Server
- App Service name (the plan can be shared)
- Cognitive Services

Change these to something that's unlikely to exist already.

These hostnames do not mean public network access must remain enabled. For a private-only deployment, configure the VNet and private endpoints on the **Networking** tab.

![Azure PaaS tab](media/screenshots/installer-tab-azure-paas.png)

#### Azure Storage

On this page, Azure PaaS storage related resources related can be configured. Again, names must be unique. You can use the default SQL server username if you'd like.

![Azure Storage tab](media/screenshots/installer-tab-azure-storage.png)

Do not provision the old screenshot's Redis block: runtime state uses the existing **Storage/Table** account. Table permissions and a private `table` endpoint matter independently of blob access.

#### Azure AI (upcoming)

Azure AI Language and optional OpenAI provisioning are on the **Azure AI** tab. **Enable prompt categorisation service** defaults off; choose/review its model, version, capacity/quota and actual processing boundary. It writes task-specific endpoint/deployment settings and grants inference access, but **does not authorise sending prompts**. Enable the separate interaction-history import/consent and explicit durable portal opt-in only after governance approval. See [Prompt categories](Prompt%20Categories).

#### Networking (optional)

If you want the solution's PaaS resources locked to a virtual network with private endpoints (no public access), configure the VNet, subnets and options on the **Networking** tab. Leave it disabled for a standard public deployment.

![Networking tab](media/screenshots/installer-tab-networking.png)

See [Private endpoints](Private%20Endpoints) for the full private-networking guide and what still needs doing manually afterwards.

#### SharePoint (Advanced Analytics & Insights Only)

>**Note:** This tab appears when **Track web traffic** or the **audit log** import is enabled on the Targets tab — the site list scopes both. But the SharePoint *install* (and the sign-in it needs) only happens when **Track web traffic** is on. With web tracking off, the site list is used purely as a URL filter, nothing is deployed to SharePoint, you are never asked to sign in, and none of the SharePoint prerequisites below apply.

This page lists the site collections where AITracker is to be installed, and the app-catalogue URL to install the SharePoint Framework Extension package to.

>How to create an app-catalogue: <https://learn.microsoft.com/en-us/sharepoint/use-app-catalog>

![SharePoint tab](media/screenshots/installer-tab-sharepoint.png)

The "domain" field is taken from the Entra ID domain backing SharePoint & Microsoft 365.

##### Signing in to SharePoint

Installing the tracker is a highly privileged operation, so the installer asks you to sign in interactively. When the install reaches the SharePoint stage it **opens your default web browser once**; the resulting token is reused for the app catalog and for every target site, and is held in memory for the duration of the install only. No SharePoint password is ever stored in the configuration file.

The account you sign in with needs:

* **SharePoint Administrator** (or Global Administrator) — to upload and tenant-deploy the SPFx package to the tenant app catalog.
* **Site Collection Administrator** on each site collection listed above — to create and secure the `SPOInsights` library and register the tracking custom actions.

Because this is a normal browser sign-in, **MFA, Conditional Access, passkeys and FIDO2 all work**.

**No app registration is required.** Any OAuth sign-in needs an Entra ID app registration behind it; rather than make you create one, the installer reuses an app Microsoft already publishes — the one behind the *SharePoint Online Management Shell* PowerShell module, the same identity `Connect-SPOService` uses. In most tenants it's already present, so there is nothing to create or consent to. It is a *delegated* sign-in, so it grants no standing access: the installer can only do what the signed-in administrator could already do.

**Sign-in app ID** and **Sign-in tenant** are only for tenants that block that app, or organisations that want their own consent record — see [Optional: use your own Entra ID app registration](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration). If you do set your own app ID, the tenant is required too.

> Upgrading from an older release? The old embedded Internet Explorer pop-up login has been replaced by this browser sign-in. Nothing about already-tracked sites changes, and there is nothing to re-run. See [Legacy SPO web setup](Legacy%20SPO%20Web%20Setup) for the previous behaviour.

#### Test the configuration

Before installing, click **Test configuration** to validate the settings and connectivity. It makes no changes and can auto-detect an existing SQL target. Resolve anything that fails before you install.

App Service content deployment uses Kudu over HTTPS/443. There is no separate FTP connectivity test or passive-port requirement.

#### Install

When everything's filled out, you should be ready to install. You can specify what tasks are to be done by the installer, from complete install & validation to just updating the solution components if needed.

![Install tab](media/screenshots/installer-tab-install.png)

Click "Install/Upgrade" button once ready.

If there are any validation errors, this is when you'll see them:

![Example error](media/deployment-guidance-example-error.png)

When the installer has all the required data it will begin the process.

Assuming there are no validation errors, the installer settings are saved locally so you don't need to configure everything again.

**Handle Installer Errors**

If possible that errors will occur the first time at least; naming conflicts etc. These should be logged by the installer so you can make any configuration changes needed.

**Save Configuration file**

In order so you don't have to fill out everything again, you can save the configuration data as a JSon file for later. The files are encrypted (or at least the sensitive fields in the file are), so a password is needed to load & save configuration files:

![Password to save configuration file](media/deployment-guidance-password-to-save-configuration-file.png)

Once you are ready to go, click "install/upgrade" to apply your chosen configuration.


You'll see the installer will create any resources that do not exist yet and will also run any actions specified above. If you're upgrading an existing solution, it's highly recommended you allow schema upgrades.

Any errors found will be logged & the installation can be run several times without any risk. If you do have any errors please verify the solution prerequisites are ready (see [prerequisites](Prerequisites)).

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

See [Portal permissions → Teams deep analytics](Portal%20Permissions#teams-deep-analytics-delegated-graph-permissions). After upgrading from a build before 1846, authorise each Team again: authorisations were kept in Redis, which is no longer used, and were not carried over.

1. Open **Administration > Teams permissions** in the web portal.
2. If the page asks, select **Connect to Microsoft Teams**. The portal takes you to Microsoft Entra ID for the delegated `Team.ReadBasic.All` and `ChannelMessage.Read.All` permissions and straight back to the page — without a prompt, once an administrator has granted consent. Signing in to the portal doesn't ask for these, so only this page needs them.
3. Select the Teams to authorise, then **Save Changes**.

If the page says **Microsoft Teams isn't connected**, it says why, and shows Entra ID's error code. Most often an administrator hasn't yet granted admin consent for the delegated permissions on the runtime app registration — see [Known Issues → AADSTS65001](Known%20Issues#aadsts65001-the-user-or-administrator-has-not-consented-to-use-the-application-with-id) and [Prerequisites → Delegated permissions](Prerequisites#delegated-permissions-optional).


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
