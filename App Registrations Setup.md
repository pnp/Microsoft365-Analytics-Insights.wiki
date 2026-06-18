# App registrations setup

The solution uses two Entra ID app registrations: an **installer** account to create the Azure resources, and a **runtime** account to read Microsoft 365 data. Create and configure both before running the installer ([Deployment Guidance](Deployment%20Guidance)) or a [manual install](Installation-%E2%80%93-Manual-Setup). For the permissions these need, see [Prerequisites -> Permissions](Prerequisites#permissions).

For both accounts follow this process:

#### Create Runtime Application

Create an app registration with Entra ID. Find the Entra ID section:

![AAD in Azure Portal](media/deployment-guidance-aad-in-azure-portal.png)

Add new app registration through portal.azure.com – the Entra ID blade.

![New app registration](media/deployment-guidance-new-app-registration.png)

New registration name: `Microsoft 365 Advanced Analytics - Runtime` or `Microsoft 365 Advanced Analytics - Installer` (you need to repeat this process for each registration).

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

