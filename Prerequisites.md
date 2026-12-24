This page is the **complete** list of prerequisites, covering every feature the solution has. Most deployments need only part of it.

> **Setting up Copilot analytics for the first time?** [Getting started](Getting%20Started) has the short list you need. Come back here when you add optional features, or when your security team wants the full picture.

> **Check before you install.** The installer's **Test Configuration** button, in **Review & deploy**, checks most of these without changing anything. Run it before installing, and again whenever you change permissions. From Stable 1857 it also checks that the Azure resource providers are registered, and the installer's **Deployment → Prerequisites** section lists exactly what your chosen options need, as a report you can export. See [Getting the installer](Deployment%20Guidance#getting-the-installer).

<a id="guide-topics"></a>
## At a glance

Permissions are the slowest part for most organisations, because they need approval. Agree them **first**.

### Always needed

- **Two Entra ID app registrations**, an *installer* app and a *runtime* app, each with a client secret. See [Solution service principals](#solution-service-principals).
- **The installer app** needs **Owner** on the solution's resource group and **Reader** on the subscription. From Stable 1859 it also needs `Microsoft.Web/sites/publish/Action` on the web app, which Owner on the resource group includes. See [Installer service principal](#installer-service-principal).
- **Registered resource providers** on the subscription: `Microsoft.Web`, `Microsoft.Sql`, `Microsoft.Storage`, `Microsoft.KeyVault`, `Microsoft.Insights` and `Microsoft.OperationalInsights`. A new installer configuration also has Service Bus and Azure AI Language switched on, which need `Microsoft.ServiceBus` and `Microsoft.CognitiveServices` unless you untick them; see [Getting started → Step 5](Getting%20Started#step-5-run-the-installer).
- **A Windows 10 or 11 machine** with .NET Framework 4.8 to run the installer, with the [network access](#network--firewall-rules) it needs.

### For Copilot analytics

- **Runtime app permissions**, with admin consent: `ActivityFeed.Read` (Office 365 Management APIs), and `User.Read.All` and `Organization.Read.All` (Microsoft Graph). Add `Reports.Read.All` if you import usage reports. See [minimum permissions for Copilot Adoption](Copilot%20Adoption%20Setup).
- **Microsoft Purview auditing** turned on. It is on by default.
- **Concealed names switched off** in Microsoft 365 reports, if you import usage reports. See [Tenant & subscription configuration](#tenant--subscription-configuration).
- **Portal access for the operator**: [create and assign `Portal.Administration`](Portal%20Permissions) to check service health. Decide separately who needs [named reports or conversation content](#portal-app-roles-for-people).
- **If upgrading a database for Copilot conversation paging**, have the DBA follow the [conversation list upgrade and paging steps](Copilot%20Conversation%20Content#conversation-list-upgrade-and-paging). There are no new runtime grants; the importer and portal should pause for the procedure change.

For Microsoft Entra authentication to Azure SQL, keep the deployment database owner separate from the App Service's contained user. That runtime user needs staging DDL in `dbo`, not database-wide DDL. See [SQL Entra access](SQL%20Entra%20Access#microsoft-entra-id-for-azure-sql) for the exact grants and the upgrade check.

### Only for the features that use them

| Feature | Extra prerequisites |
|---|---|
| Copilot file and meeting details | `Sites.Read.All`; `OnlineMeetings.Read.All` plus a [Teams application access policy](Copilot#meeting-enrichment-also-needs-a-teams-application-access-policy) |
| <a id="copilot-ai-interaction-history-needs-its-own-consent"></a>Copilot prompt statistics (interaction history) | `AiEnterpriseInteraction.Read.All`, granted explicitly. For pilot groups or the optional licensed-only filter, see [Copilot AI interaction history needs its own consent](Runtime%20Permissions#copilot-ai-interaction-history-needs-its-own-consent). |
| Copilot audit backfill (Preview) | `AuditLogsQuery.Read.All`, granted explicitly |
| Tenant-wide DLP events | `ActivityFeed.ReadDlp` |
| Agent costs | A Power Platform role for app-only capacity, a delegated billing connection for Copilot Studio usage reports, and Cost Management Reader for Azure costs. Environment-name lookup is optional. See [Agent costs setup](Agent%20Costs%20Setup). |
| Agent 365 package catalog | `CopilotPackages.Read.All` and a Microsoft Agent 365 licence |
| Microsoft 365 usage reports | `Reports.Read.All`, and the `Microsoft.Automation` resource provider for the profiling runbooks |
| Teams and channels | `Group.Read.All`. It also covers reading each channel's tabs and the Teams apps behind them; see [Runtime permissions](Runtime%20Permissions#microsoft-graph--microsoft-365-api-permissions-application) about `AppCatalog.Read.All` |
| Teams calls | `CallRecords.Read.All`, Service Bus (`Microsoft.ServiceBus`) and the runtime app's client secret. A certificate alone cannot run call-record ingestion or check the webhook subscription. |
| Teams deep analytics | The delegated `Team.ReadBasic.All` and `ChannelMessage.Read.All` permissions, and the runtime app's client secret to connect Teams and refresh that connection. Team metadata such as membership, channels and tabs uses a separate app-only connection and can use a certificate. |
| Sent email | `Mail.ReadBasic.All` for metadata, or `Mail.Read` when Azure AI Language sentiment scoring reads message bodies. Restrict access in Exchange Online to approved mailboxes. Also needs **User Entra ID extended metadata**: the sent-email import scans the mailboxes of users the user import has stored. See [Runtime permissions](Runtime%20Permissions#microsoft-graph--microsoft-365-api-permissions-application) |
| Limiting imports to Entra groups | See [group scoping permissions](Runtime%20Permissions#microsoft-graph--microsoft-365-api-permissions-application). Without a resolved scope, most imports run unfiltered; Copilot interaction history reads nobody. See [Security model → Data privacy](Security%20Model#data-privacy). |
| <a id="power-platform-auditing-must-be-turned-on"></a>Power Platform activity | Power Platform auditing turned on for each environment. See [Power Platform auditing must be turned on](Runtime%20Permissions#power-platform-auditing-must-be-turned-on) |
| SharePoint page tracking | A SharePoint administrator to sign in during installation, the tenant app catalog, and `Data.Read` on the Application Insights API. Classic pages also need custom scripts allowed |
| Sentiment, language and keywords | Azure AI Language (`Microsoft.CognitiveServices`) |
| Prompt categories | An Azure OpenAI deployment (`Microsoft.CognitiveServices`) and an explicit opt-in. See [Prompt categories](Prompt%20Categories) |
| Private endpoints | `Microsoft.Network`, a virtual network, and an installer machine inside it. See [Private endpoints](Private%20Endpoints) |

[Runtime permissions](Runtime%20Permissions) lists every permission the runtime app can use, and what each one is for.

**Since Stable 1875:** [Sent-email sentiment language](Importer%20Tuning%20Reference) adds the optional `SentEmailSentimentLanguage` App Service setting. It selects one model for all newly scored email, not automatic language detection, and doesn't change the permissions or rescore older mail.

---

## Solution service principals

This solution uses two service principals:

- a **runtime account** that reads the required Microsoft 365 APIs and accesses the solution's Azure resources at run time, and
- an **installation account** the installer uses to create & update the solution's Azure resources.

Keep the Installer and Runtime **application IDs**, enterprise-application **object IDs**, credentials and grants separate. An app registration defines the application; its enterprise application is the service principal to which Azure roles are assigned. See [applications and service principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals).

You will need **client IDs & secrets for both**. See [Create Runtime Application](App%20Registrations%20Setup#create-runtime-application) and [Create Installation application](App%20Registrations%20Setup#create-installation-application) for how to create them, then grant the permissions described under [Permissions](#permissions) below.

---

## Permissions

Three sets of permissions are involved: Azure roles for the installer app, Microsoft 365 permissions and Azure roles for the runtime app, and app roles for the people who use the portal.

### Installer service principal

The installer (control-panel) application creates the solution's Azure resources in a single resource group. Its service principal needs Azure RBAC:

- **Owner** of the solution Azure resource group.
- **Reader** on the subscription.

**Since Stable 1859** ([PR #828](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/828)), the installer deploys the website and WebJobs, and checks the WebJobs afterwards, through the App Service's Kudu (SCM) site with this app's Microsoft Entra token. So it needs `Microsoft.Web/sites/publish/Action` on the web app; Owner and Contributor on the resource group both include it. It no longer turns SCM basic authentication back on, so it works where policy forbids basic authentication. It falls back to the site's basic publishing credentials only when Kudu refuses the token and basic authentication is still on.

### Runtime service principal

The runtime app needs Microsoft 365 permissions, which an administrator grants with admin consent, and Azure roles on the solution's resources, which the installer assigns for you. Which permissions you need depends on the imports you switch on. Both are listed in full in **[Runtime permissions](Runtime%20Permissions)**; [At a glance](#at-a-glance) above summarises them by feature.

For Teams, **Test Configuration** can explain the credential requirement, but it doesn't prove which credential the deployed web app and importer will use. Check **Service health** after deployment. Supply the secret through your normal deployment process, not in the exported Prerequisites report.

### Portal app roles (for people)

Follow the **[illustrated portal roles guide](Portal%20Permissions)**. Create the roles on the **runtime app registration** and assign people or groups on its **enterprise application**.

App role | Grants
-|-
`Portal.Administration` | The portal's **Administration** area.
`Portal.SeePII` | Data about identifiable people: per-person lists, named rankings and their exports, plus the user filter that can narrow figures to a few people.
`Portal.ConversationContent` | Retained Copilot prompts, responses and summaries (since Stable 1867). Add `Portal.SeePII` for sign-in names and selecting a person. This does not enable capture.

The installer grants none of these. They are not API permissions and need no admin consent. Aggregate reports need no portal role. [Restricting sign-in](Portal%20Permission%20Verification#restrict-who-can-sign-in) is optional and separate.

**Current upgrade check:** bypassing the global report filter, user lookup and one-person licence diagnostics/refresh require **Administration and See PII**. Score settings, leadership configuration, catalog reporting, prompt opt-in and billing connection are Administration operations. Operational records may identify the administering account. Neither role grants conversation access.

**Prompt insights:** since Stable 1875, the prompt phrase and language rankings need See PII. Assign the existing `Portal.SeePII` role only to approved readers who need those rankings. Weekly sentiment does not require this role. No new runtime permission or consent is needed.

---

## Deployment credentials

In addition to the two service principals, the following **user credentials** are needed during deployment.

User credentials | Description | When
-|-|-
An admin who is **SharePoint Administrator** (or Global Administrator) **and** Site Collection Administrator on each target site | Signs in interactively (a browser window opened by the installer) so the installer can deploy the SPFx add-in to the tenant app-catalog and register the tracker on each site collection. **No password is stored** — the token lives in memory for the install only — and **no extra app registration is required.** | **Only if tracking SharePoint web traffic** (**Web sessions** in the installer's **Workloads** section)
Azure subscription owner credentials. | Needed to grant **owner** rights to the installer service account on the Azure resource-group and **read** rights to the subscription.  Once granted, these user credentials should not be needed again. | Initial deployment
An identity with **CONTROL** on the analytics database (`dbo` or a member of `db_owner`) | Applies the database upgrade: either the installer's SQL deployment identity, or a DBA who runs the manual scripts. The upgrade to 64-bit Copilot interaction IDs (since Stable 1875, [PR #1126](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1126)) replaces tables' keys, types and procedures, and without CONTROL it stops before changing anything. **Never give it to the App Service's identity.** | Initial deployment and updates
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
App registration for the **installation account**, in the Entra ID tenant where the Azure resources will be created | Client ID and secret for the app registration.
App registration for the **runtime account**, in the Microsoft 365 tenant's Entra ID | Client ID and secret for the app registration, with the Microsoft 365 API permissions it needs (see [Permissions](#permissions)).
Concealed names in Microsoft 365 reports: **switched off**. Needed only if you import usage reports. | In the Microsoft 365 admin center, go to **Settings → Org settings → Services → Reports** and clear **Display concealed user, group, and site names in all reports**. See [Microsoft's guidance](https://learn.microsoft.com/en-us/office365/troubleshoot/miscellaneous/reports-show-anonymous-user-name). While names are concealed, usage reports carry hashes instead of people, so they can't be matched to anyone.<br/><br/>Since Stable 1856 ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)) the importer refuses a usage report whose identities are all concealed, saves nothing from it and tries again each day; the weekly SharePoint site usage report skips sites whose names are concealed. Either way the error log names the setting to change. See [Usage reports and email troubleshooting → Usage reports are refused](Usage%20Reports%20and%20Email%20Troubleshooting#usage-reports-are-refused-because-identities-are-concealed). Builds before 1856 created a placeholder user for each hash instead, so one person could appear twice; 1856 deletes those placeholder users and their usage-report rows unless the `CleanUpConcealedIdentityUsers` app setting is `false`. See [Usage reports and email troubleshooting → Placeholder users from concealed usage reports](Usage%20Reports%20and%20Email%20Troubleshooting#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading).
**Optional:** SharePoint Online Application Catalog | Only if tracking SharePoint web traffic. For the tenant being deployed to, the Application catalog needs to be available & configured to upload of the SharePoint Framework Extension.
**Optional:** Entra ID app registration for the SharePoint sign-in | **Not normally needed.** The installer signs in with Microsoft's built-in *SharePoint Online Management Shell* app, so there is nothing to register. Only tenants that disable or block that application need their own public-client app — see [Optional: use your own Entra ID app registration](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration).
**Optional**: custom scripts on sites/tenant | Custom scripts need to be enabled on any target SharePoint site collection for classic page tracking: [Allow or prevent custom scripts in SharePoint sites](https://learn.microsoft.com/en-us/sharepoint/allow-or-prevent-custom-script). Modern pages do not require this.
Resource providers registered on the subscription that will hold the resources. See [Register a resource provider](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types#register-resource-provider). | **Always:** `Microsoft.Web`, `Microsoft.Sql`, `Microsoft.Storage`, `Microsoft.KeyVault`, `Microsoft.Insights` and `Microsoft.OperationalInsights`.<br/><br/>**Only when the feature that needs them is on:**<br/>`Microsoft.Automation`: the **Usage reports** import, for the profiling runbooks<br/>`Microsoft.ServiceBus`: Service Bus, which the Teams **Call and meetings logs** import needs. The installer's Service Bus option is on by default in a new configuration<br/>`Microsoft.CognitiveServices`: Azure AI Language (sentiment, language and keywords; **Enable cognitive analytics** is on by default in a new configuration) or the prompt categorisation model<br/>`Microsoft.Network`: private networking<br/><br/>`Microsoft.Cache` is no longer needed: the solution stopped using Redis in Stable 1846.
Azure policies for the selected network configuration. | Public network access is not required for a private-only deployment. Ensure policies allow the Azure resources, private endpoints, VNet integration and DNS resources selected for the deployment; a blanket exception for public IPs or endpoints is not required.
Storage network access appropriate to the deployment. | For a public-network deployment, allow trusted Microsoft services and the installer machine's IP/CIDR as required. For a private-only deployment, provide private endpoint access and run the installer from a machine connected to the VNet; a public IP firewall rule is not needed.

---

## Network & firewall rules

The installer's **Deployment → Prerequisites** section lists the destinations the options you've chosen need, as a report you can export for your network team. The two tables below are the complete list: one for the machine that runs the installer, and one for the deployed App Service. Both use HTTPS on TCP 443 unless a row says otherwise.

### From the installer machine

Destination | When | Why
-|-|-
`login.microsoftonline.com` | Always | Tokens for the installer app, and for the runtime app when **Test Configuration** runs. SharePoint page tracking also signs you in to SharePoint through the default browser and receives the reply on a loopback port, so allow `http://localhost` (ephemeral port) on the installer machine too. Blocking either makes that sign-in hang or fail.
`management.azure.com` | Always | Azure Resource Manager: creates and configures the Azure resources.
`<app-name>.scm.azurewebsites.net` | Always | Publishes the website and continuous WebJobs through Kudu ZIP deployment. No FTP passive-port range is required. From Stable 1859 the installer signs in to it with its Microsoft Entra token, so SCM basic authentication can stay off.
`<vault-name>.vault.azure.net` | Always | Writes the runtime app's secret to the key vault.
`<sql-server>.database.windows.net`, TCP 1433 | Always | Creates and upgrades the database. If the server uses the **Redirect** connection policy on its public endpoint, also allow TCP 11000–11999 to Azure SQL. A private endpoint has its own port requirements; see [Azure SQL connectivity architecture](https://learn.microsoft.com/en-us/azure/azure-sql/database/connectivity-architecture).
`graph.microsoft.com` and `manage.office.com` | When you run **Test Configuration** | It checks the runtime app's permissions with real, read-only calls.
`api.github.com`, `github.com` and GitHub's release-asset download host (commonly `release-assets.githubusercontent.com`) | **Release & packages** set to **Latest stable release on GitHub** | Reads the latest release and downloads its ZIPs. Test an actual ZIP download from the installer machine, not just the GitHub home page. If this isn't allowed, download the release through an approved route and choose **Local downloads**.
`icanhazip.com` | **Recommended.** Public-network deployments only | The installer opens the Azure SQL firewall for its own public IP address, which it learns from Key Vault where it can and from `icanhazip.com` otherwise. An existing rule that already covers the address, such as a corporate range you added, is left alone; if none does, the installer creates or updates a rule called **O365 Adv Analytics Setup Rule**. If it can't work out its address, it leaves the rules unchanged and the database step repairs the rule from the address Azure SQL reports. Not needed for a private-only deployment.

The SCM hostname is the App Service name with `.scm.azurewebsites.net` appended. In restricted environments, allow HTTPS to that hostname before running installation or upgrade.

**Behind a proxy?** In the installer, **Window → Proxy Configuration** has a **Use proxy for deployment** option for the installer's own requests. It doesn't change the deployed web app's outbound network.

### From the App Service at run time

The website and its two WebJobs make these outbound calls themselves, independently of the installer, so test them from the App Service, not from your workstation. Private endpoints for SQL, Storage and Key Vault don't give a private route to Microsoft Graph or the other Microsoft 365 APIs.

Destination | When
-|-
`login.microsoftonline.com` | Always (tokens)
`graph.microsoft.com` | Microsoft Graph imports: users and licences, Teams, calls, usage reports, Copilot reports and history, sent email and the other optional Graph features
`manage.office.com` | Audit-based imports: Copilot interactions, SharePoint audit, Power Platform and DLP
The pre-authenticated CSV download host that Graph's usage reports redirect to (commonly `reports.office.com`) | Usage-report imports
`api.powerplatform.com` | Copilot Studio credit imports
`management.azure.com` | Azure cost import
`<storage-account>.blob.core.windows.net` and `<storage-account>.table.core.windows.net` | Always
`<vault-name>.vault.azure.net` | Always
`api.applicationinsights.io` and your Application Insights resource's ingestion endpoint (from its connection string; it can be regional) | Always
`<sql-server>.database.windows.net`, TCP 1433, plus TCP 11000–11999 with the public endpoint's **Redirect** connection policy | Always
`<service-bus>.servicebus.windows.net`, TCP **5671** (AMQP over TLS) and 443 | Teams calls. Opening 443 alone isn't enough. Microsoft Graph must also be able to reach the portal's calls webhook over HTTPS
`<language-account>.cognitiveservices.azure.com` | Azure AI Language, when enabled
`<openai-account>.openai.azure.com` | Prompt categorisation, when enabled

**SharePoint page tracking:** every tracked user's browser must also reach your Application Insights ingestion endpoint and the portal over HTTPS. See [Application Insights IP addresses](https://learn.microsoft.com/en-us/azure/azure-monitor/app/ip-addresses).

---

## Installer machine

We need at least one Windows 10/11 PC (virtual is fine) with the following configuration to run the installation from.

Element | Details
-|-
**Web tracking only**: a modern default web browser (Edge, Chrome, Firefox) | The installer opens it to sign in to SharePoint. Not needed if **Web sessions** is off under **Workloads**.
**Optional**: SharePoint Online Management Shell | <https://www.microsoft.com/en-us/download/details.aspx?id=35588> — no longer needed by the installer. Only required to run the legacy AITracker PowerShell scripts, or `Set-SPOsite -DenyAddAndCustomizePages 0`. See [Legacy SPO web setup](Legacy%20SPO%20Web%20Setup#legacy-sharepoint-online-management-shell-on-the-installer-machine).
PowerShell execution policy | Follow organisational policy. Where permitted, use **RemoteSigned** (e.g. `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`) and unblock a reviewed downloaded script. Do not require machine-wide `Unrestricted`.
Windows version | Windows 10/11 or Windows Server 2016/2019
.Net framework 4.8 runtime installed. | <https://dotnet.microsoft.com/download/dotnet-framework/net48>
**Recommended**: SQL Server Management Studio, to interact with database from. | <https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15>
Windows Defender SmartScreen / application control | Verify release provenance and use an approved exception or the documented deployment path if the executable is blocked. Do not disable enterprise protections to install.

For private-only deployments, run the installer from a VM connected to the configured VNet so it can reach private SQL, Key Vault, and App Service SCM endpoints.

Please use the "test configuration" functionality in the installer app to verify requirements are met.
