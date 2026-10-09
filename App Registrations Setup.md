# App registrations setup

The solution uses two Entra ID app registrations: an **installer** account to create the Azure resources, and a **runtime** account to read Microsoft 365 data. Create and configure both before running the installer ([Deployment Guidance](Deployment%20Guidance)) or a [manual install](Installation-%E2%80%93-Manual-Setup). For the permissions these need, see [Prerequisites -> Permissions](Prerequisites#permissions).

> **Two registrations is the whole list.** SharePoint web tracking needs an administrator to sign in interactively during install, but it does **not** need a third app registration — the installer uses Microsoft's built-in *SharePoint Online Management Shell* application. Only tenants that block that app need to register their own; see [Optional: use your own Entra ID app registration](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration).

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

Store the secret **Value** privately before leaving the page; it cannot be retrieved afterwards. Do **not** copy the Secret ID instead, and do not capture the value in a screenshot or share it in an issue.

Go to application overview. Copy & store application registration ID and the directory ID:

![App registration details](media/deployment-guidance-app-registration-details.png)

The application should be now created. You need the client ID, secret value, and directory ID for **both** installer & runtime applications.

>**Important**: both accounts need to be in the same Entra ID directory.

#### Grant permissions to the Office 365 Management and Graph APIs

The runtime service principal must have permissions granted to the activity and Graph API. This is not something granted by default, so needs to be added after registration.

The list of permissions can be found in the [prerequisites docs](Prerequisites#permissions).

In the runtime app registration, click "API permissions" and then "Add a permission".

There are two sources we need to read data from: `Office 365 Management API` and `Microsoft Graph`.

Add the **Application** permissions listed in [Prerequisites → Permissions](Prerequisites#permissions) for the imports you plan to enable. Add the two **Delegated** Microsoft Graph permissions only if you will use Teams deep analytics, and when you add them choose **Delegated permissions** rather than **Application permissions** — both names exist as each type. When you have finished, every row on the **API permissions** page should show **Granted for** *your organisation* in the **Status** column.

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

For the web application to correctly authenticate users, its URL must be registered as a **reply URL (redirect URI)** on the runtime app registration, and **ID tokens** must be enabled.

This is documented on its own page — including the exact URL format (the HTTPS root with a trailing slash), the token settings to enable, handling multiple environments, and how to troubleshoot the common `AADSTS50011` redirect-URI-mismatch error:

> 📄 **[Runtime app reply URLs](Runtime%20App%20Reply%20URLs)**

>**Note**: this step requires the URL of the Azure App Service you have (or will have) created. You may need to come back to it once the app service exists — but don't skip it, as it's required for the website to work.

#### Create the portal app roles on the Runtime application

From Stable build 1846, the web portal decides who may use its **Administration** area, and who may see data about individual people, from two **app roles** on the runtime app registration: `Portal.Administration` and `Portal.SeePII`. Nobody holds them until you assign them — including whoever runs the installer — so create and assign them as part of setup. This is also where you limit who can sign in to the portal at all:

> 📄 **[Portal permissions](Portal%20Permissions)**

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

Finally, register the web app's URL as a reply URL on the runtime app registration so users can sign in to the website — see **[Runtime app reply URLs](Runtime%20App%20Reply%20URLs)** (we recommend doing this once the app service exists, as you'll need its URL) — and assign the portal's app roles to the people who will use it — see **[Portal permissions](Portal%20Permissions)**.
