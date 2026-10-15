# Prerequisites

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

![Graphical user interface, application Description automatically generated](media/prerequisites-solution-service-principals.png)

You will need **client IDs & secrets for both**. See [Create Runtime Application](App%20Registrations%20Setup#create-runtime-application) and [Create Installation application](App%20Registrations%20Setup#create-installation-application) for how to create them, then grant the permissions described under [Permissions](#permissions) below.

---

## Permissions

The system requires various permission prerequisites to work. Please verify these are in place before installation.

> **Important:** permissions are a customer-specific dependency that can take time to organize & agree — we recommend organizing them **first**.

### Installer service principal

The installer (control-panel) application creates the solution's Azure resources in a single resource group. Its service principal needs Azure RBAC:

- **Owner** of the solution Azure resource group.
- **Reader** on the subscription.

### Microsoft 365 runtime service principal

The runtime account needs **two kinds** of access, both described below:

1. **Microsoft Graph & Microsoft 365 API permissions** — to read Microsoft 365 data (consented by an Azure AD administrator).
2. **Azure RBAC roles** — data-plane access to the Azure resources the solution deploys (assigned automatically by the installer).

> **Note:** the solution can run without some of the API permissions if an incomplete dataset is acceptable. Where access isn't granted, it logs an error and continues working.

#### Microsoft Graph & Microsoft 365 API permissions (application)

> **Important:** without an Azure AD administrator's consent, these permissions will not be active.

API | Permission | Reason
-|-|-
Graph | AppCatalog.Read.All | Reading apps in the Teams app catalog.
Graph | CallRecords.Read.All | Reading call-record data after calls are made.
Graph | CopilotPackages.Read.All | **(Optional.)** Reading the Microsoft Agent 365 Package Management API catalog. Required only when `Agent365PackageCatalog` is enabled. Requires a Microsoft Agent 365 license, admin consent, and the global cloud. See [Agent 365 package catalog](Agent%20365%20Package%20Catalog).
Graph | Group.Read.All | Enumerating Teams data and reading the direct members of groups named in `UserGroupsFilter`; both WebJobs need it when that filter is used. It also covers the upcoming optional [leadership group](Copilot%20Adoption%20Leadership%20Comparison). `GroupMember.Read.All` is sufficient for leadership membership alone, not a replacement for all other group reads. See [import scoping](Configuration%20Reference#restricting-imports-to-entra-groups-usergroupsfilter).
Graph | OnlineMeetings.Read.All | Reading Copilot event meeting context. **Also needs a Teams application access policy** — see [Copilot → Meeting enrichment also needs a Teams application access policy](https://github.com/pnp/Microsoft365-Analytics-Insights/wiki/Copilot#meeting-enrichment-also-needs-a-teams-application-access-policy).
Graph | Organization.Read.All | Reading SKUs for users at an org level.
Graph | Reports.Read.All | Reading user and device usage reports, **and the three Microsoft 365 Copilot usage reports** when `GraphCopilotUsageReports` is enabled. Global cloud only. A missing or unconsented grant now **fails** the report import rather than recording an empty day — see [Copilot → Copilot usage reports](https://github.com/pnp/Microsoft365-Analytics-Insights/wiki/Copilot#copilot-usage-reports).
Graph | Sites.Read.All | Reading SharePoint file metadata for Copilot file events (via `/sites/{id}/lists/{listId}/items`).
Graph | AiEnterpriseInteraction.Read.All | **(Optional, and not granted by the installer.)** Reading Microsoft 365 Copilot AI interaction history, i.e. prompt history. Required **only** when `CopilotInteractionHistory` is enabled. This one needs **explicit admin consent** — see [Copilot AI interaction history needs its own consent](#copilot-ai-interaction-history-needs-its-own-consent) below.
Graph | AuditLogsQuery.Read.All | **(Optional, and not granted by the installer.)** Searching the Microsoft 365 unified audit log for Copilot interactions older than the live import can reach. Required **only** to run a [Copilot audit backfill](Copilot#backfilling-older-copilot-history-preview) (Preview). Needs **explicit admin consent**. It can read the whole audit log, so you can remove it again once you no longer need the backfill.
Graph | Mail.Read | (Optional) Reading mailbox sent items for the Sent Email Import feature. Required only when `SentEmails` is enabled in `ImportJobSettings`. See [Sent Email Import](https://github.com/pnp/Microsoft365-Analytics-Insights/tree/main/src/AnalyticsEngine/WebJob.Office365ActivityImporter.Engine/Graph/Email).
Graph | User.Read.All | Resolving user IDs to email addresses. Required for various processes.
Office 365 Management | ActivityFeed.Read | Reading audit data for SharePoint Online events, **and for Power Platform adoption events** (Power Apps, Power Automate, Power BI, Copilot Studio — read from both the legacy `PowerApps`/`MicrosoftFlow` workloads and the unified `PowerPlatform` admin activity feed). See [Power Platform auditing prerequisites](#power-platform-auditing-must-be-turned-on) below — the events will not flow unless Power Platform auditing is enabled per environment.
Office 365 Management | ActivityFeed.ReadDlp | **(Optional, and not granted by the installer.)** Reading Data Loss Prevention policy events (the `DLP.All` feed). Required **only** when `ImportDlp` is enabled. This is a **separate grant from `ActivityFeed.Read`** with its own admin consent. **You do not need it for Copilot DLP reporting** — see [Data Loss Prevention import is optional, and is not what powers Copilot DLP reporting](#data-loss-prevention-import-is-optional-and-is-not-what-powers-copilot-dlp-reporting) below.
Application Insights API | Data.Read | Reading Application Insights data. Only needed for web-traffic imports. 

> **No longer required:** `TeamsAppInstallation.ReadForUser.All`. It existed for per-user Teams app-install tracking, which was **removed** in Stable build 1807. If it is still granted you can revoke it; nothing reads it any more. See [Data Collection → Per-user Teams apps tracking (removed)](https://github.com/pnp/Microsoft365-Analytics-Insights/wiki/Data-Collection#per-user-teams-apps-tracking-removed).

##### Copilot AI interaction history needs its own consent

The `CopilotInteractionHistory` import is deliberately harder to turn on than the others, and there are **three** separate prerequisites — all of them must be in place or the import does nothing:

1. **`AiEnterpriseInteraction.Read.All`, admin-consented.** The installer does **not** request or grant this permission. An Entra administrator has to add it to the runtime app registration and grant admin consent explicitly. Without it the import fails rather than silently recording an empty run.
2. **The `M365_COPILOT_BUSINESS_CHAT` service plan on each user.** Users without it return nothing.
3. **A scope, in practice.** The Graph endpoint (`/copilot/users/{id}/interactionHistory/getAllEnterpriseInteractions`) is **one HTTP call per user**. At the ~200,000-user design target an unscoped run would mean 200,000 Graph calls per import cycle. Point it at a pilot group with `UserGroupsFilter`; the import is also capped per cycle as a backstop.

> **Privacy — read before enabling.** The importer never stores prompt or response text; it stores derived statistics (word counts, attachment counts, response latency and similar). **However**, if Cognitive Services is also configured, prompt text is sent to Azure AI Language so that language, sentiment and keywords can be extracted and stored. Extracted keywords can amount to a whole short prompt. That is a new egress path for prompt content out of your tenant and should be a conscious, documented decision — see [Security Model → Copilot prompt content](https://github.com/pnp/Microsoft365-Analytics-Insights/wiki/Security-Model#copilot-prompt-content).

(Optional) If you need to access Yammer data, the setup needed is explained in [/export · Yammer Developer Site](https://developer.yammer.com/docs/data-export-api).

##### Data Loss Prevention import is optional, and is not what powers Copilot DLP reporting

The `ImportDlp` toggle and its `ActivityFeed.ReadDlp` permission are **entirely optional**. The solution installs, runs and reports perfectly well without them, and the installer neither requests nor grants the permission.

**The single most important point:** the "DLP impact on Copilot" report — which agents and people are being blocked, and by which policies — **does not need this permission or this toggle**. That data arrives on the Copilot interaction records you are already importing under `Copilot`.

Why: DLP policies scoped to the **"Microsoft 365 Copilot and Copilot Chat"** location do **not** emit records on the `DLP.All` feed at all. Microsoft documents that feed's workloads as Exchange Online, Endpoint and SharePoint/OneDrive only. A Copilot block is instead reported *inside* the `CopilotInteraction` record, on `AccessedResources[].Status` and `AccessedResources[].PolicyDetails`, next to `AgentId` / `AgentName` — which is also the only reason per-agent attribution is possible at all. See [Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot).

So the two DLP sources answer different questions:

| | Needs `ActivityFeed.ReadDlp`? | Enabled by | Answers |
|---|---|---|---|
| Copilot-embedded DLP | **No** | `Copilot` (already on for Copilot reporting) | Which **agents** and people were blocked, and by which policies |
| `DLP.All` feed | **Yes** | `ImportDlp` | Tenant-wide policy activity across Exchange, SharePoint/OneDrive and endpoint devices |

Turn `ImportDlp` on only if you want that second, tenant-wide picture. Note it can **never** be attributed to a Copilot agent: DLP records carry the literal `UserKey = "DlpAgent"` and no agent identity, so the report shows them in their own section and deliberately does not join them to Copilot activity.

**If you enable it without the permission, nothing else breaks.** The DLP subscription is treated as optional: the importer logs a warning naming the missing grant, drops that one feed for the cycle, and every other workload imports normally. Once an administrator consents, DLP data starts arriving on the next cycle with no reinstall.

> **Privacy:** the solution deliberately does **not** request the separate *"Read DLP policy events including sensitive details"* permission. It records that a policy fired — the policy, rule, severity and action — and never the content that triggered it.

##### Power Platform auditing must be turned on
The `ActivityFeed.Read` permission lets the importer **read** Power Platform audit events from the Office 365 Management Activity API, but those events only exist if Power Platform auditing is enabled in the tenant. **No Power Platform adoption data will appear in reports until a Power Platform / global admin completes the steps below.**

1. **Confirm Microsoft Purview Audit is enabled at the tenant level.** Usually on by default, but a tenant admin can verify (and turn it on if necessary) from the Microsoft Purview portal. See [Microsoft Purview auditing solutions overview](https://learn.microsoft.com/en-us/purview/audit-solutions-overview). This single setting is enough for Power BI / Fabric activity events to flow — there is no separate Power BI tenant toggle to enable.
2. **Configure and turn on auditing for each Power Platform production environment** you want to monitor (applies to Power Apps, Power Automate, Copilot Studio and Dataverse). This is the step that's most often missed — adoption events for those workloads only flow for environments where auditing has been explicitly turned on. See [Overview of Power Platform activity logging and auditing in Microsoft Purview → Configure and turn on auditing for each Power Platform environment](https://learn.microsoft.com/en-us/power-platform/admin/activity-logging-auditing/activity-logs-overview).

Per-workload Microsoft Learn references the importer is built against:

| Workload | Microsoft Learn |
|---|---|
| Power Apps | [View Power Apps activity logs in Microsoft Purview](https://learn.microsoft.com/en-us/power-platform/admin/activity-logging-auditing/activity-logs-power-apps) |
| Power Automate | [View Power Automate activity logs in Microsoft Purview](https://learn.microsoft.com/en-us/power-platform/admin/activity-logging-auditing/activity-logs-power-automate) |
| Power BI | [Track user activities in Power BI](https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-auditing) (no separate tenant toggle — uses the Purview audit log) |
| Copilot Studio | [Audit Copilot Studio activities in Microsoft Purview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-logging-copilot-studio) |
| Power Platform admin (unified) | [Power Platform Administrator Activity (RecordType 256)](https://learn.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-schema#auditlogrecordtype) |

If reports show empty Power Platform tables after deploy, the most likely cause is that auditing is on for the tenant but not for the target Power Apps / Automate / Copilot Studio environment(s). Validate by searching the [Microsoft Purview portal](https://purview.microsoft.com/) audit log for the corresponding activity (e.g. `LaunchPowerApp`, `FlowRunStarted`, `ViewReport`) before suspecting the importer.

#### Delegated permissions (optional)

Teams delegated permissions are needed only for deep Teams analytics and are requested through **Connect to Microsoft Teams**, not ordinary sign-in. The upcoming **billing connection** is a separate optional delegated Power Platform flow. Choose **Delegated**, not the similarly named application permissions, for these connections.

> **Older builds asked for these at every sign-in.** Before Stable build 1846, a runtime app registration without consent for them stopped *anyone* signing in, with `AADSTS65001`. See [Known Issues](Known%20Issues#aadsts65001-the-user-or-administrator-has-not-consented-to-use-the-application-with-id).

API | Permission | Reason
-|-|-
Graph | ChannelMessage.Read.All | Reading channel messages in the Teams an administrator authorises for deep analytics (see [Enable Deep Analytics for Teams](Deployment%20Guidance#enable-deep-analytics-for-teams)). Always needs admin consent.
Graph | Team.ReadBasic.All | Listing the administrator's own Teams on the Teams permissions page.
Power Platform API | CopilotStudio.Licenses.Read; EnvironmentManagement.Environments.Read | **Upcoming consumption connection only.** Add/grant delegated consent on the runtime registration, use the same authorised administrator, register the exact Web `/signin-agent-costs` callback and provide durable Storage/Table access. See [Agent costs setup](Agent%20Costs%20Setup#consumption-connect-the-billing-administrator).

#### Azure RBAC roles (data-plane)

Beyond the API permissions above, the runtime service principal needs **data-plane access to the Azure resources** the solution deploys (so it can read/write storage, call Azure AI Language, and send/receive Teams-call messages). The installer **assigns these Azure RBAC roles automatically** — on the solution **resource group** — when you install or re-run it. They are listed here so you can pre-grant, audit, or assign them manually (for example for a binaries-only redeploy, or where policy restricts who may create role assignments).

| Azure RBAC role | Scope | Why | When |
|---|---|---|---|
| **Reader** | Resource group | Read resource metadata, including Application Insights. | Always |
| **Storage Blob Data Contributor** | Resource group | Create containers and read/write blobs. | Always |
| **Storage Table Data Contributor** | Resource group | Read/write the `AnalyticsState` table for runtime state and table-based checkpoints when shared-key storage access is disabled. | Always |
| **Cognitive Services User** | Resource group | Data-plane calls to Azure AI Language (sentiment / key-phrase) when key auth is disabled. | If Cognitive Services is enabled |
| **Cognitive Services OpenAI User** | Model resource / installer-managed group scope | Inference for the optional prompt-categorisation backend's runtime Entra credential, not permission to send prompts | Upcoming installer-managed Foundry service enabled; assign manually for an approved existing deployment |
| **Azure Service Bus Data Owner** | Resource group | Send (calls webhook) and receive (importer) on the Teams-calls queue via Entra ID RBAC instead of a SAS key. | If Service Bus (Teams calls) is enabled |

> **Service Bus:** if your namespace has **local (SAS) authentication disabled**, the importer authenticates with Entra ID RBAC and **requires** the *Azure Service Bus Data Owner* role above. Re-running the installer assigns it; for a binaries-only redeploy, assign it once manually or the calls processor will return `401 Unauthorized`.


> **Key Vault:** the runtime service principal is granted **secret Get/List** via a Key Vault **access policy** (not an Azure RBAC role) so it can read the runtime secret. The installer adds this automatically.

> **The optional agent-cost imports need two grants the installer deliberately does NOT make.** Both are tenant-wide or subscription-wide privilege grants, so they are left to an administrator who can make that decision:
>
> | Import | Grant needed | Scope | Who can grant it |
> |---|---|---|---|
> | **Copilot Studio capacity** | Power Platform Reader for the runtime enterprise application | Tenant | Power Platform Administrator |
> | **Upcoming Copilot Studio consumption** | Delegated Power Platform consent and connected administrator with billing access; no app-only fallback | Shared deployment connection | Entra consent administrator and authorised billing/portal administrator |
> | **Azure costs** (`AzureCostManagement`) | **Cost Management Reader** | Every scope you want to read | Owner / User Access Administrator on that scope, or a billing admin for EA/MCA |
>
> The Azure import additionally does nothing until you set the **`AzureCostScopes`** app setting — it has no default. Without these, ticking the boxes produces authorization failures or an empty report rather than data. Full setup: [Agent costs](Agent%20Costs).

### Portal app roles (for people)

From Stable build 1846, the web portal checks two Entra ID **app roles** that you create on the runtime app registration and assign to people or groups:

App role | Grants
-|-
`Portal.Administration` | The portal's **Administration** area.
`Portal.SeePII` | Data about identifiable people: per-person lists, named rankings and their exports, plus the user filter that can narrow figures to a few people.

Nobody holds either role until you assign it, including whoever runs the installer, so decide who gets which before you upgrade. They are not API permissions and need no admin consent. See [Portal permissions](Portal%20Permissions).

**Upcoming upgrade check:** global report-filter bypass requires both roles. Score settings, leadership configuration, catalog reporting, prompt opt-in and billing connection are Administration operations; that role does not grant See PII. Operational records may identify the administering account, while person-level analytics/exports require See PII.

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
De-identified information on Microsoft 365: **disabled**. | If "de-identified reports" setting is enabled, the import cannot match Teams or Activity usage reports.  <https://learn.microsoft.com/en-us/office365/troubleshoot/miscellaneous/reports-show-anonymous-user-name>  This setting isn’t critical but without de-identified reports disabled, activity across all workloads won’t be matched to the same user. For example: SharePoint will show user activity for the right user record, but Teams device activity will only show data for anonymized usernames. The result is this solution will look like x2 users, one anonymized and one real for the same user activity.
**Optional:** SharePoint Online Application Catalog | Only if tracking SharePoint web traffic. For the tenant being deployed to, the Application catalog needs to be available & configured to upload of the SharePoint Framework Extension.
**Optional:** Entra ID app registration for the SharePoint sign-in | **Not normally needed.** The installer signs in with Microsoft's built-in *SharePoint Online Management Shell* app, so there is nothing to register. Only tenants that disable or block that application need their own public-client app — see [Optional: use your own Entra ID app registration](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration).
**Optional**: custom scripts on sites/tenant | Custom scripts need to be enabled on any target SharePoint site collection for classic page tracking: <https://support.office.com/en-us/article/allow-or-prevent-custom-script-1f2c515f-5d7e-448a-9fd7-835da935584f?ui=en-US&=amp&rs=en-US&ad=US&fromAR=1>  Modern pages do not require this.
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
