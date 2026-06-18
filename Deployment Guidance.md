# Deployment Guidance

The following sections document the steps required to deploy the Office 365 Advanced Analytics Engine solution components.

The deployment can be done automatically or manually - but installation is highly recommended to be done with the installer/control-panel application if possible.

First, go ahead and read the [prerequisites page](Prerequisites). Then come back here once you have understood them.

> **Useful references while you configure:** the [Configuration reference](Configuration%20Reference) (every app setting and connection string) and the [Security & permissions model](Security%20Model) (how the runtime account authenticates and what it can access).

## Getting the installer

Solution assets are available via:

* Github Releases: <https://github.com/pnp/Microsoft365-Analytics-Insights/releases>
* The downloads site: <https://m365advancedanalytics.azurewebsites.net>

This site contains the latest stable & testing builds from the DevOps repository pipelines.

The primary package you will need is the installer/control-panel application which is what installs the solution. The installer will install or update an install but can also test the readiness of the configuration loaded without making any changes.

Copy the Office 365 Advanced Analytics Engine solution component build assets provided to a machine that complies with the installer machines prerequisites.

![Sources tab in the installer](media/screenshots/installer-tab-sources.png)

To deploy via the installer, you need only download that which will then download the other assets automatically. The installer is in `ControlPanelApp`; download, extract and run `AnalyticsInstaller.exe` (note: it's called "Control Panel" as it was originally intended to do more than just install the solution).

If you are deploying manually or you're installing a specific build via the installer, you will need to download the assets manually:

Package | Description
-|-
AITrackerInstaller.zip|JavaScript + PowerShell to insert into SPO sites to track web-usage.
AppInsightsImporter.zip|This is the web-job binaries to import data from Application Insights
Office365ActivityImporter.zip|This is the web-job binaries to import activity from Office 365.
Website.zip|The app service website contents including the Graph webhook endpoint for call tracking.

The installer can install a specific build if needed:

![Sources tab in the installer](media/installer-tab-sources-manual.png)

Unless otherwise requested, we recommend installing the latest stable build.

### Configuration Settings

Before being able to run the installation process either manually or automatically, the following information is needed.

Entra ID | Description
-|-
Installation service principal credentials | The service principal used by the installer/control-panel to create Azure resources.
Run-time service principal credentials | The service principal used by the runtime web-job to import Office 365 activity & Graph data.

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
Azure Cache for Redis | Connection string
Azure Service Bus | Connection string
SQL Server name, admin username and password | Configuration for the database server to create. Must be a unique name.
SQL Database name | Name of the database to create on the SQL Server.

SharePoint | Description
-|-
Site collection URLs | Where to deploy the tracking script & enable activity tracking. One URL per line.
App catalog URL | Site collection of app catalogue for tenant.
SharePoint credentials | Credentials of a user with site collection rights on each of the supplied site collections to install solution on.

## Configure solution components

There are two methods to deploy the solution: automatic via the control-panel application, and manually. If you are using the control-panel/installer automatic method (recommended), you need an installation service principal.

**Express version:**

If you just want a quick overview of the installation process:

1.  Register an application in Entra ID to install solution with.
2.  Register an application in Entra ID to read Office 365 activity data.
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
2.  Azure service providers enabled (see "**Prerequisite Azure & Office 365 Configuration**").
3.  Ports open from installer machine for FTPS & SQL (see "**Prerequisite Firewall Rules**").
4.  Office 365 reports anonymisation is **disabled** - <https://learn.microsoft.com/en-us/microsoft-365/troubleshoot/miscellaneous/reports-show-anonymous-user-name>
5.  **Recommended**: run a "test configuration" from installer before attempting any installation:

![Test Configuration button higlighted](media/installer-test-configuration.png)

When no errors are seen here, there's a good chance the installer will work. Any errors should be reviewed before installing.

### Prepare for deployment

As described above, we need x2 service accounts – an installation account for installing the solution, and a runtime application to import data from Office 365.

For both accounts follow this process:

#### Create Runtime Application

Create an app registration with Entra ID. Find the Entra ID section:

![AAD in Azure Portal](media/deployment-guidance-aad-in-azure-portal.png)

Add new app registration through portal.azure.com – the Entra ID blade.

![New app registration](media/deployment-guidance-new-app-registration.png)

New registration name: `O365 Advanced Analytics - Runtime` or `O365 Advanced Analytics - Installer` (you need to repeat this process for each registration).

![Create app registration. 1st step](media/deployment-guidance-create-app-registration-1st-step.png)

Leave the "redirect URIs" for now, but we will need to add them later for the runtime application. Click "Register" to create the application registration.

You should now be sent to the new application you've just created. Next, we need to add a client secret.

![Adding a new secret](media/deployment-guidance-adding-a-new-secret.png)

Create a new client secret for the app registration with the following information:

- **Description**: whatever you want. Blank is fine.
- **Expires**: the maximum amount you can (or a date you'll have to change the secret & update configuration).

Click "add" and the secret will be generated. Copy & store the key that is shown.

![Add button](media/deployment-guidance-add-button.png)

Remember to save the secret `value` – we will need this later. Do NOT copy the `Key ID`.

![Copy the secret value](media/deployment-guidance-copy-the-secret-value.png)

Go to application overview. Copy & store application registration ID and the directory ID:

![App registration details](media/deployment-guidance-app-registration-details.png)

The application should be now created. You need the client ID, secret value, and directory ID for **both** installer & runtime applications.

>**Important**: both accounts need to be in the same Entra ID directory.

#### Grant permissions to the Office 365 Management and Graph APIs

The runtime service principal must have permissions granted to the activity and Graph API. This is not something granted by default, so needs to be added after registration.

The list of permissions can be found in the [prerequisites docs](Prerequisites#permissions).

In the runtime app registration, add the permissions in the following screenshot. Click "API permissions" and then "Add a permission".

There are two sources we need to read data from: `Office 365 Management API` and `Microsoft Graph`.

The permissions for the Office runtime application should look like this if you need all the permissions used (see your solution specific documentation):

![API permissions](media/deployment-guidance-api-permissions.png)

When permissions are added initially, they are not granted until an Entra ID administrator can consent to them.

>**Important:** grant admin consent to the application to complete configuration.

![Admin consent button](media/deployment-guidance-admin-consent-button.png)

This may take some time internally within your organisation to get approved.

All Entra ID permissions should now be configured for the runtime application.

#### Testing Runtime application

Once the permissions above have been set, you can validate them in the installer application easily. Open the installer/control-panel, and just fill out these fields:

![Credentials tab in the installer](media/installer-credentials-runtime.png)

Then on the **Install** tab, click "Test Configuration"

![Test results shown](media/installer-test-configuration-apis.png)

When testing configuration, no changes are made in any way to anything. The installer just simulates similar reads the importer web-jobs will do and reports their success.

#### Add Platform configurations to Runtime application

For the web application to correctly authenticate users, its URL must be set up in the runtime application.

>**Note**: this authentication configuration step requires you know the URL of the Azure App Service you have or will-have created. You may need to come back to this step once the app service is created. Please don't forget though, as this is required for the website to work.

1.  In the app registration, add a new platform configuration by clicking in Authentication and then "Add a platform".
2.  Choose "Web application" and add the URL of the app service as redirect URL.

    ![Configure platforms](media/deployment-guidance-configure-platforms.png)

    Add your web application URL as seen in the configuration wizard:

    ![App Service URL in the installer](media/installer-app-service-url.png)

    Once the web-app is created (so you know the name is valid), copy the root URL into the application registration configuration.

    ![Configure Web platform in app registration panel](media/deployment-guidance-configure-web-platform-in-app-registration-panel.png)

    This redirect URL needs to be the root of your app service, HTTPS.

3.  Click on "Configure" to add the configuration.

#### Create Installation application

Follow the same process above to create a runtime service principal. For this account, no permissions are added, we just need an application registration & secret.

#### Create Azure resource group

For the installer we need to grant it permissions to an existing resource group in the Azure subscription. From the portal, create a new resource group:

![Create a resource group](media/deployment-guidance-create-a-resource-group.png)

Once created we can add the installer permissions to it.

#### Grant Installer permissions

In the resource group, add the installer account to list of role assignments:

![Resource group IAM](media/deployment-guidance-resource-group-iam.png)

Next find the role `owner`.

![Add role assignment](media/deployment-guidance-add-role-assignment.png)

Next pick who we want to add as "owner" to this group.

![Select the service principal as member](media/deployment-guidance-select-the-service-principal-as-member.png)

Select members and search for the installer account. Selecting it will add it to the select list.

![Select button](media/deployment-guidance-select-button.png)

Confirm we have the right permissions:

![Double check everything](media/deployment-guidance-double-check-everything.png)

Click "review + assign" to verify one last time.

![Triple check again](media/deployment-guidance-triple-check-again.png)

When you click this a 2nd time, Azure will add the role:

![Azure banner showing the status](media/deployment-guidance-azure-banner-showing-the-status.png)

The installer account has been added to the resource group.

Next, we need to do the same for the subscription, but with `reader` permissions. Go to the subscription that hosts the resource group:

![Subscriptions list](media/deployment-guidance-subscriptions-list.png)

In access control, add a new role:

![Subscription IAM](media/deployment-guidance-subscription-iam.png)

This time add `reader` role:

![Assgn the role](media/deployment-guidance-assgn-the-role.png)

Great! The installer should now be able to create all the resources needed.

#### Enable Implicit Grant Flow for Runtime application

Implicit grant flow must be enabled so that users can login to the web application that's created for the solution.

>**Note**: we recommend doing this after the app service has been created as you'll need the app service URL.

First, we need to add "web" as a platform on the runtime app registration:

![Add a Redirect URI](media/deployment-guidance-add-a-redirect-uri.png)

From the "authentication" blade, add "web":

![Add the Web platform](media/deployment-guidance-add-the-web-platform.png)

Enter the base URL of your app service:

![Adding the app service as redirect URI](media/deployment-guidance-adding-the-app-service-as-redirect-uri.png)

Make sure that both `Access tokens` and `ID tokens` checkboxes are ticked.

Test the configuration by accessing the root URL of the web-app.

## Solution installation – Automatic Setup

>**Note**: Follow these steps using the installer application. For manual installation and creation of the required Azure resources, visit this page: [Install manually](Installation-–-Manual-Setup)

The first step is to set up the data collection.

There is an installer application to help setup everything, but it needs permissions in Entra ID to do so. If it doesn't work because of permissions or any other reason, the manual installation is the fallback method & explained too.

>**Important**: The installer account needs to be in the same tenant as Office 365.

### Run the installer

Extract the control panel application & run `AnalyticsInstaller.exe`. You may be interrupted by Windows SmartScreen:

![Windows SmartScreen](media/deployment-guidance-windows-smartscreen.png)

Click "more info" and then "run anyway". If you don't have that option, you need to configure Windows Defender SmartScreen to only warn (the default Windows setting).

### Verify resource group permissions

All the Azure resources will be created in a single resource group. We recommend pre-creating this resource group and assigning `owner` rights to the installer account for this group only.

![Resource group IAM](media/deployment-guidance-resource-group-iam-2.png)

The installer can also create the resource group if the installer account has the right permissions on the subscription.

### Fill in installer fields

Next, we need to fill out the remaining configuration. Trying to save the configuration will tell you if there's any validation errors/missing data.

>**Note**: the screenshots in this documentation may not reflect the exact experience of the installer you see. The same information will be there however, just maybe differently presented.

#### Targets

Pick the data you want to import and/or the solution you wish to install. For Adoptify, the list of imports is preselected:

![Targets tab - Adoptify](media/installer-targets-adoptify.png)

See the Adoptify deployment guide for more information about setting up this solution specifically.

For Advanced Analytics & Insights, you can customise what data-sources you wish to import:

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

The following resources need unique names in Azure as they will by default have public endpoints, so public & unique DNS names are needed:

- Key vault
- Storage
- SQL Server
- Redis
- App Service name (the plan can be shared)
- Cognitive Services

Change these to something that's unlikely to exist already.

![Azure PaaS tab](media/screenshots/installer-tab-azure-paas.png)

#### Azure Storage

On this page, Azure PaaS storage related resources related can be configured. Again, names must be unique. You can use the default SQL server username if you'd like.

![Azure Storage tab](media/screenshots/installer-tab-azure-storage.png)

#### Networking (optional)

If you want the solution's PaaS resources locked to a virtual network with private endpoints (no public access), configure the VNet, subnets and options on the **Networking** tab. Leave it disabled for a standard public deployment.

![Networking tab](media/screenshots/installer-tab-networking.png)

See [Private endpoints](Private%20Endpoints) for the full private-networking guide and what still needs doing manually afterwards.

#### SharePoint (Advanced Analytics & Insights Only)

>**Note:** You only need to do this if you are planning on using the SPO Insights part of the solution.

This page needs the credentials for the SharePoint sites where the tracking code (AITracker) is going to be injected. This is a highly privileged process, so site collection admin credentials are needed.

Also, in this page is the list of site collections where AITracker is to be installed, and the app-catalogue URL to install the SharePoint Framework Extension package to.

>How to create an app-catalogue: <https://docs.microsoft.com/en-us/sharepoint/use-app-catalog>

![SharePoint tab](media/screenshots/installer-tab-sharepoint.png)

The "domain" field is taken from the Entra ID domain backing SharePoint & Office 365.

#### Test the configuration

Before installing, click **Test configuration** to validate the settings and connectivity — it makes no changes, and auto-detects existing SQL / FTP details where it can. Resolve anything that fails before you install.

![Test configuration results](media/screenshots/installer-test-configuration.png)

It can also auto-detect existing SQL and FTP details where they already exist:

![Auto-detected SQL / FTP settings](media/screenshots/installer-solution-test-settings-autodetect.png)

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

![Installation running](media/screenshots/installer-deploy-in-progress.png)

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

In order to do this though, a user has to give analytics access to each Team proactively.

![](media/deployment-guidance-teams-analytics-access.png)

Note: the page can take a few seconds to load the 1st time.

Teams that have access given will be crawled next import cycle; usually 3-4 of hours later latest.

### Enable Access to Yammer

If you're running Yammer analytics, you need to grant access to Yammer data as an administrator so the importer can read anything.

Open the administration website and navigate to "/yammerauth" page.

![Yammer auth page](media/deployment-guidance-yammer-auth-page.png)

You'll be asked to login and authorise the application.

Once successful, Yammer will redirect back to the analytics site with a code that'll be converted into an access key & stored in Redis for yammer crawling.

![Yammer code got got](media/deployment-guidance-yammer-code-got-got.png)

The Yammer export uses the [export](https://developer.yammer.com/docs/data-export-api) endpoint to retrieve data.

### Enable Activity and Usage Analytics extensions

There is an extension where you can enable enhanced user activity analytics capabilities to the solution, so you can report on aggregate usage stats per demographic like "job title", "department" etc.

This gives the ability to split the data by demographic and see which workloads and Office 365 capabilities aren't being harnessed at a much more granular level than standard reports.

Enabling this extension will provision additional tables in the SQL database. There are two Power BI reports that use these extra tables to give you these statistics.

![Activity Analytics report screenshot](media/activity-analytics-report.png)

Review the instructions here to setup the analytics extensions: [Set up analytics](Analytics)

## Further reading

- [Verify the deployment](Verify)
- [Troubleshooting](Troubleshooting)
- [Known issues](Known%20Issues)
- [Database Schema](Database%20Schema)
