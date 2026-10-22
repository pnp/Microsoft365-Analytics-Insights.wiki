## Guide topics

This entrypoint links to focused guides; detailed procedures, limitations and reference material are retained in the pages below.

- [Runtime Permissions](Runtime%20Permissions)

---

This solution has various prerequisites that should be confirmed as ready before installation. Review the sections below to understand what's needed, and verify which areas of data collection you require before deciding whether a given prerequisite applies.

The main requirements are around the **two Azure AD application registrations** the solution uses (an *installer* app and a *runtime* app), the **permissions** granted to them, and some **Azure / Microsoft 365 configuration** on the target tenant and subscription.

> **Tip:** many of these can be pre-verified with the installer's **Test configuration** button — run it before (and during) installation to confirm requirements are met.
>
> Use the current installer's output, not an old screenshot, as the result of the readiness test.
>
> See [here](Deployment%20Guidance#getting-the-installer) for obtaining the installer application.
>
> **Only need Copilot Adoption?** See the [minimum Copilot Adoption permissions](Copilot%20Adoption%20permissions) for the small baseline and the optional grants for additional reports and enrichment.

---

## Solution service principals

This solution uses two service principals:

- a **runtime account** that reads the required Microsoft 365 APIs and accesses the solution's Azure resources at run time, and
- an **installation account** the installer uses to create & update the solution's Azure resources.

Keep the Installer and Runtime **application IDs**, enterprise-application **object IDs**, credentials and grants separate. An app registration defines the application; its enterprise application is the service principal to which Azure roles are assigned. See [applications and service principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals).

You will need **client IDs & secrets for both**. See [Create Runtime Application](App%20Registrations%20Setup#create-runtime-application) and [Create Installation application](App%20Registrations%20Setup#create-installation-application) for how to create them, then grant the permissions described under [Permissions](#permissions) below.

---

## Permissions

The system requires various permission prerequisites to work. Please verify these are in place before installation.

> **Important:** permissions are a customer-specific dependency that can take time to organize & agree — we recommend organizing them **first**.

### Installer service principal

The installer (control-panel) application creates the solution's Azure resources in a single resource group. Its service principal needs Azure RBAC:

- **Owner** of the solution Azure resource group.
- **Reader** on the subscription.

### Portal app roles (for people)

From Stable build 1846, the web portal checks two Entra ID **app roles** that you create on the runtime app registration and assign to people or groups:

App role | Grants
-|-
`Portal.Administration` | The portal's **Administration** area.
`Portal.SeePII` | Data about identifiable people: per-person lists, named rankings and their exports, plus the user filter that can narrow figures to a few people.

Nobody holds either role until you assign it, including whoever runs the installer, so decide who gets which before you upgrade. They are not API permissions and need no admin consent. See [Portal permissions](Portal%20Permissions).

**Current upgrade check:** global report-filter bypass requires both roles. Score settings, leadership configuration, catalog reporting, prompt opt-in and billing connection are Administration operations; that role does not grant See PII. User lookup and one-person licence diagnostics/refresh require **both**. Operational records may identify the administering account; person-level analytics/exports require See PII.

---

## Deployment credentials

In addition to the two service principals, the following **user credentials** are needed during deployment.

User credentials | Description | When
-|-|-
An admin who is **SharePoint Administrator** (or Global Administrator) **and** Site Collection Administrator on each target site | Signs in interactively (a browser window opened by the installer) so the installer can deploy the SPFx add-in to the tenant app-catalog and register the tracker on each site collection. **No password is stored** — the token lives in memory for the install only — and **no extra app registration is required.** | **Only if tracking SharePoint web traffic** ("Track web traffic" on the Targets tab)
Azure subscription owner credentials. | Needed to grant **owner** rights to the installer service account on the Azure resource-group and **read** rights to the subscription.  Once granted, these user credentials should not be needed again. | Initial deployment
Windows 10/11 machine with local administrator rights for installer machine. | Needed to install the solution — see [Installer machine](#installer-machine). | Initial deployment and updates

> **Nothing new to register for SharePoint.** The interactive sign-in uses Microsoft's built-in *SharePoint Online Management Shell* application. Only tenants that block that app need their own Entra ID app registration — see [Optional: use your own Entra ID app registration](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration).
>
> Older releases used an embedded Internet Explorer pop-up and asked for a SharePoint username and password. That is gone; see [Legacy SPO web setup](Legacy%20SPO%20Web%20Setup) if you are on an older build.

---

## Azure & Microsoft 365 configuration

These details and settings should be clarified / configured before deployment.

### Deployment details

Element | Description
-|-
Azure Subscription Name | Name of the subscription to deploy solution to.
Azure Subscription Id | ID of Azure subscription.
Microsoft 365 Tenant | Name of the Microsoft 365 Tenant being deployed to.
**Optional**: Microsoft 365 Tenant Global SharePoint Administrator | Only if tracking SharePoint web traffic. A SharePoint (or Global) Administrator who is also a site collection administrator on the sites being deployed to. Signs in interactively in a browser during install — no password is entered into the installer.
`onmicrosoft.com` domain for Microsoft 365 | Tenant name used for Microsoft 365 resources.

### Tenant & subscription configuration

Element | Description
-|-
App registration for **installation account** in target Azure AD where PaaS resources will be created| Client ID + secret for app registration.
App registration for **Microsoft 365** **runtime account** in target Azure AD used by Microsoft 365 | Client ID + secret for app registration. App registration must have permissions to Microsoft 365 APIs (see [Permissions](#permissions)).
De-identified information on Microsoft 365: **disabled**. | If "de-identified reports" setting is enabled, the import cannot match Teams or Activity usage reports.  <https://learn.microsoft.com/en-us/office365/troubleshoot/miscellaneous/reports-show-anonymous-user-name>  This setting isn’t critical but without de-identified reports disabled, activity across all workloads won’t be matched to the same user. For example: SharePoint will show user activity for the right user record, but Teams device activity will only show data for anonymized usernames. The result is this solution will look like x2 users, one anonymized and one real for the same user activity.<br/><br/>**Unreleased** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)): the importer no longer creates those anonymised users. A usage report whose identities are all concealed is refused, nothing from it is saved, and it's tried again each day; the weekly SharePoint site usage report skips sites whose names are concealed. Either way the error log names the setting to change: in the Microsoft 365 admin center, **Settings → Org settings → Services → Reports**, clear **Display concealed user, group, and site names in all reports**. See [Troubleshooting → Usage reports are refused](Troubleshooting#usage-reports-are-refused-because-identities-are-concealed). The same release also deletes the anonymised users that released builds created, together with their usage-report rows, unless the `CleanUpConcealedIdentityUsers` app setting is `false`; see [Troubleshooting → Placeholder users from concealed usage reports](Troubleshooting#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading).
**Optional:** SharePoint Online Application Catalog | Only if tracking SharePoint web traffic. For the tenant being deployed to, the Application catalog needs to be available & configured to upload of the SharePoint Framework Extension.
**Optional:** Entra ID app registration for the SharePoint sign-in | **Not normally needed.** The installer signs in with Microsoft's built-in *SharePoint Online Management Shell* app, so there is nothing to register. Only tenants that disable or block that application need their own public-client app — see [Optional: use your own Entra ID app registration](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration).
**Optional**: custom scripts on sites/tenant | Custom scripts need to be enabled on any target SharePoint site collection for classic page tracking: [Allow or prevent custom scripts in SharePoint sites](https://learn.microsoft.com/en-us/sharepoint/allow-or-prevent-custom-script). Modern pages do not require this.
Resource providers enabled on Azure subscription being used by the solution – see <https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types> | These resource-providers need to be enabled on the subscription used to create the PaaS resources:<br/>Microsoft.Automation<br/>Microsoft.Cache<br/>Microsoft.Insights<br/>Microsoft.KeyVault<br/>Microsoft.OperationalInsights<br/>Microsoft.ServiceBus (optional; only required when Teams **Calls** import is enabled — Service Bus can be disabled in the installer otherwise)<br/>Microsoft.Sql<br/>Microsoft.Storage<br/>Microsoft.Web<br/>Microsoft.CognitiveServices (optional; used if sentiment analysis is wanted)
Azure policies for the selected network configuration. | Public network access is not required for a private-only deployment. Ensure policies allow the Azure resources, private endpoints, VNet integration and DNS resources selected for the deployment; a blanket exception for public IPs or endpoints is not required.
Storage network access appropriate to the deployment. | For a public-network deployment, allow trusted Microsoft services and the installer machine's IP/CIDR as required. For a private-only deployment, provide private endpoint access and run the installer from a machine connected to the VNet; a public IP firewall rule is not needed.

---

## Network & firewall rules

These outbound network rules are needed from the installer machine / app service.

Service | Rule | Description
-|-|-
SQL Server | TCP outbound 1433 to your destination SQL server DNS. | Used by installer to create/update database.
Entra ID sign-in | HTTPS outbound 443 to `https://login.microsoftonline.com`, plus loopback (`http://localhost`, ephemeral port) allowed on the installer machine | **Only if tracking SharePoint web traffic.** The installer opens the default browser to sign in to SharePoint and receives the reply on a local loopback port. Blocking loopback or the login endpoint makes the sign-in hang or fail.
App Service SCM endpoint | TCP outbound 443 to `https://<app-name>.scm.azurewebsites.net` | Used to publish the website and continuous WebJobs through Kudu ZIP deployment. No FTP passive-port range is required.
IP Checker | **Recommended** – HTTP port 80 to website <http://icanhazip.com> with no proxy blocking | Used to detect the installer's public IP for the SQL firewall rule in a public-network deployment. Not needed for a private-only deployment. If setup cannot reach the site due to proxy restrictions, add a firewall rule to SQL Server with name "O365 Adv Analytics Setup Rule" so setup will not detect the public IP or create the rule.
Azure Monitor rules | Several IP addresses | Application Insights needs to be accessible from all client machines that are to be tracked - <https://learn.microsoft.com/en-us/azure/azure-monitor/app/ip-addresses>

The SCM hostname is the App Service name with `.scm.azurewebsites.net` appended. In restricted environments, allow HTTPS to that hostname before running installation or upgrade.

---

## Installer machine

We need at least one Windows 10/11 PC (virtual is fine) with the following configuration to run the installation from.

Element | Details
-|-
**Web tracking only**: a modern default web browser (Edge, Chrome, Firefox) | The installer opens it to sign in to SharePoint. Not needed if "Track web traffic" is off.
**Optional**: SharePoint Online Management Shell | <https://www.microsoft.com/en-us/download/details.aspx?id=35588> — no longer needed by the installer. Only required to run the legacy AITracker PowerShell scripts, or `Set-SPOsite -DenyAddAndCustomizePages 0`. See [Legacy SPO web setup](Legacy%20SPO%20Web%20Setup#legacy-sharepoint-online-management-shell-on-the-installer-machine).
PowerShell execution policy | Follow organisational policy. Where permitted, use **RemoteSigned** (e.g. `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`) and unblock a reviewed downloaded script. Do not require machine-wide `Unrestricted`.
Windows version | Windows 10/11 or Windows Server 2016/2019
.Net framework 4.8 runtime installed. | <https://dotnet.microsoft.com/download/dotnet-framework/net48>
**Recommended**: SQL Server Management Studio, to interact with database from. | <https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15>
Windows Defender SmartScreen / application control | Verify release provenance and use an approved exception or the documented deployment path if the executable is blocked. Do not disable enterprise protections to install.

For private-only deployments, run the installer from a VM connected to the configured VNet so it can reach private SQL, Key Vault, and App Service SCM endpoints.

Please use the "test configuration" functionality in the installer app to verify requirements are met.
