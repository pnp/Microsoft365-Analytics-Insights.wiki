<a id="guide-topics"></a>
**In this section:** [Runtime State Reference](Runtime%20State%20Reference) · [Importer Tuning Reference](Importer%20Tuning%20Reference) · [Optional Services Configuration](Optional%20Services%20Configuration)

The **installer** writes core deployment settings. Some tuning/diagnostic settings are deliberately manual, and the score/taxonomy controls shipped in Stable 1852 are saved through the portal rather than as ordinary App Service flags. This page identifies those differences.

On a deployed solution the settings live on the **App Service → Configuration**:
- **Application settings** — the `appSettings` keys below.
- **Connection strings** — the SQL / Service Bus / Storage entries below.

When running locally they come from the project's `App.config` / `Web.config`. See also [Security & permissions model](Security%20Model) for how the secrets are protected, and [What data is collected](Data%20Collection) for what each import produces.

> Almost everything defaults to **opt-in / off**, so an unconfigured install will not start writing data unexpectedly. The exception is [anonymous usage reporting](#anonymous-usage-telemetry), which is on until you untick it.

## Connection strings

| Name | Purpose |
|---|---|
| `SPOInsightsEntities` | The analytics **SQL database** (Entity Framework). The single source of reporting data. Authenticates with **Microsoft Entra ID** when the string carries no `User ID` / `Integrated Security` / `Authentication=` keyword and the server is `*.database.windows.net` — otherwise a SQL login is used. See [Security Model → Microsoft Entra ID for Azure SQL](SQL%20Entra%20Access#microsoft-entra-id-for-azure-sql). |
| `ServiceBus` | Service Bus namespace (Teams **Calls** queue). Only present when the Calls import is enabled. Authenticated with Entra ID RBAC — the SAS key in the string is ignored. |
| `Storage`, `AzureWebJobsStorage`, `AzureWebJobsDashboard` | The storage account (WebJobs host, blob storage for logs and PowerShell SQL extensions, and the `AnalyticsState` Azure Table used for runtime state). [Message tracing](Optional%20Services%20Configuration#message-tracing-optional-diagnostics), when it's on, saves its captures to a blob container here too. |


## What to import — `ImportJobSettings`

`ImportJobSettings` is a `;`-separated list controlling **which importers run**. Omitted flags default to `False`; order does not matter. Enable only the imports whose consent/governance prerequisites are ready. Choose them in the installer, which also writes the settings that depend on them (`ContentTypesListAsString` and `CopilotCostConnectionEnabled`) and rewrites all three on every run: see [Troubleshooting → Enabling/disabling imports](Troubleshooting#enablingdisabling-imports) before changing them by hand.

For example, a Copilot/reporting deployment might choose:

```text
GraphUsersMetadata=True;Copilot=True;GraphCopilotUsageReports=True;GraphUsageReports=True
```

The following is a **full flag inventory, not a recommended value to copy blindly**:

```
ActivityLog=True;Copilot=True;GraphCopilotUsageReports=True;CopilotInteractionHistory=True;ImportPowerPlatform=True;ImportDlp=True;CopilotStudioCredits=True;AzureCostManagement=True;Agent365PackageCatalog=True;WebTraffic=True;GraphUsageReports=True;GraphTeams=True;GraphUsersMetadata=True;Calls=True;SentEmails=True;CopilotCostManagement=True
```

| Flag | Enables | Needs |
|---|---|---|
| `WebTraffic` | SharePoint web tracking (page hits, clicks, sessions, page metadata) via the AITracker JavaScript. | Application Insights + AITracker deployed to sites. |
| `ActivityLog` | **SharePoint** audit-log import from the Office 365 Management Activity API (`Audit.SharePoint`) — file and page activity, sharing, syncs. Copilot and Power Platform ride the separate `Audit.General` feed and are gated by their own flags below. | `ActivityFeed.Read`. |
| `Copilot` | **Microsoft 365 Copilot interactions** from the audit feed (`Audit.General`) — app host, agent (including custom agents), accessed resources, AI models, response messages and estimated Copilot Credits. Also what powers the **DLP impact on Copilot** report and the **Copilot Adoption** area. Independent of `GraphCopilotUsageReports`, which pulls Microsoft's own published figures instead. | `ActivityFeed.Read` (no extra grant). See [Copilot analytics](Copilot). |
| `GraphUsageReports` | Daily/weekly usage reports (SharePoint, Teams, Outlook, OneDrive, Yammer, Microsoft 365 apps). | `Reports.Read.All`. |
| `GraphTeams` | Teams metadata (teams, channels, tabs) and optional deep chat analytics. | `Group.Read.All` (+ delegated perms for deep analytics). |
| `GraphUsersMetadata` | User attributes & SKUs for all seen users. | `User.Read.All`, `Organization.Read.All`. |
| `GraphCopilotUsageReports` | The three **Microsoft 365 Copilot usage reports** from Graph (user-count summary, user-count trend, per-user usage detail). This is Microsoft's own official Copilot reporting — the same figures the Microsoft 365 admin centre shows — and is independent of `Copilot`, which reads interactions from the audit feed. | `Reports.Read.All`. Global cloud only. |
| `CopilotInteractionHistory` | **Copilot AI interaction history (prompt history).** Stores derived statistics by default. [Conversation content](Portal%20Permissions#copilot-conversations) is a separate opt-in. See the warning below before enabling. | `AiEnterpriseInteraction.Read.All` (**explicit admin consent — not granted by the installer**), the `M365_COPILOT_BUSINESS_CHAT` service plan per user, and in practice `UserGroupsFilter` to scope it. |
| `Calls` | Teams call records (via the webhook + Service Bus queue). | `CallRecords.Read.All` + Service Bus. |
| `SentEmails` | Sent-email import from each user's `sentitems` folder. | `Mail.Read`. |
| `ImportPowerPlatform` | **Power Platform** workload — PowerApps, Power Automate, Power BI and Copilot Studio (all delivered via the `Audit.General` feed). **Opt-in / default off** (newer workload); when off these events are dropped at ingest and their staging merges don't run. When you enable it in the installer, the installer also subscribes the importer to `Audit.General`. | `ActivityFeed.Read`. |
| `ImportDlp` | **(Optional.)** Tenant-wide **Data Loss Prevention** policy activity from the separate `DLP.All` feed — Exchange Online, SharePoint/OneDrive and endpoint devices. **Not needed for Copilot DLP reporting**, which rides on the Copilot interaction records under `Copilot`. Safe to leave off. | `ActivityFeed.ReadDlp` — a **separate grant** from `ActivityFeed.Read`, with its own admin consent, **not granted by the installer**. |
| `CopilotStudioCredits` | Copilot Studio consumption and capacity, separate from Power Platform authoring/activity audit. **Consumption is delegated only.** Stable 1852-1861 derived it from per-person licensing routes that Microsoft has since deprecated, so expect it to stop importing on those builds; builds with the usage reports import read Microsoft's Copilot Credit usage reports (preview), per agent and never per person ([status](Agent%20Costs#copilot-studio-consumption-status)). Capacity stays app-only. | [Billing administrator connection](Agent%20Costs%20Power%20Platform%20Access#consumption-connect-the-billing-administrator), delegated Power Platform consent and shared Storage/Table access; Power Platform Reader for app-only capacity. No app-only consumption fallback. |
| `AzureCostManagement` | **Daily Azure spend** from Microsoft Cost Management, for the scopes and meters you configure. Resource-scoped, so it can never be attributed per user. | `Cost Management Reader` on each scope (**not granted by the installer**) plus the `AzureCostScopes` app setting. See [Agent costs](Agent%20Costs). |
| `Agent365PackageCatalog` | **Available in 1852; off by default.** Daily catalog/aggregate usage snapshot, not billed usage. Missing metrics remain unknown; explicit null last-used means Never used. | `CopilotPackages.Read.All` with application admin consent, Agent 365 licence and global cloud. See [Agent 365 package catalog](Agent%20365%20Package%20Catalog). |
| `CopilotCostManagement` | **Preview; off by default (Stable 1856).** Microsoft 365 Copilot credit history from the Microsoft Graph **beta** cost-management APIs, read with a separately connected **delegated** reader account rather than the runtime app's application permissions. The installer mirrors it into the `CopilotCostConnectionEnabled` app setting, so the web app and the importer agree whether the preview is on. | A portal administrator (`Portal.Administration`) connects the reader on **Administration → Connections → Copilot credit history (preview)**. Needs the `Storage` connection string; there is no in-memory fallback. See [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection). |

For a step-by-step permissions walkthrough and a rerunnable PowerShell script, see [Agent costs setup](Agent%20Costs%20Setup).

See [Prerequisites → Permissions](Prerequisites#permissions) for the full permission detail and [What data is collected](Data%20Collection) for the resulting data.

> **Removed in Stable build 1807: `GraphUserApps`.** Per-user Teams app-install tracking is gone — the flag is ignored if present, the import no longer exists, and `TeamsAppInstallation.ReadForUser.All` is no longer needed. Direct callers of `detail?category=app-installs` in User Data Lookup now receive **HTTP 400**. See [Data Collection → Per-user Teams apps tracking (removed)](Data%20Collection#per-user-teams-apps-tracking-removed).

> **Before enabling `CopilotInteractionHistory`:** even with full capture off, [Cognitive Services](#cognitive-services-optional) can send prompt text to Azure AI Language for language, sentiment and keyword analysis. A stored keyword can amount to a whole short prompt. Limit whose interactions you import with `UserGroupsFilter` or, for this import alone, `CopilotInteractionHistoryGroupsFilter`. If both are set, only people in both scopes are included. The [report filter](Report%20Filter) doesn't restrict collection or access to retained conversations.

> **Prompt categories, shipped in 1852, are a second, independent prompt-egress decision.** They use interaction history, not audit text, and require a durable portal opt-in plus a compatible model. Leaving Azure AI Language unconfigured does **not** disable Foundry categorisation. See [Prompt categories](Prompt%20Categories) before provisioning/enabling either enrichment.

> **`ImportDlp` is optional and safe to leave off.** It is **not** what powers the "DLP impact on Copilot" report — Copilot DLP blocks are carried on the Copilot interaction records themselves, so that report works with only the `Copilot` import and needs no DLP permission. `ImportDlp` adds the tenant-wide picture from the separate `DLP.All` feed, which can never be attributed to a Copilot agent. If you switch it on before an administrator has consented to `ActivityFeed.ReadDlp`, the importer logs a warning, skips that one feed and **every other workload keeps importing normally**. See [Prerequisites → Data Loss Prevention import is optional](Runtime%20Permissions#data-loss-prevention-import-is-optional-and-is-not-what-powers-copilot-dlp-reporting).

<a id="default-health-monitoring-pending-release"></a>
## Default health monitoring

**Released in 1854** through [PR #760](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/760). Saved installer schema **3.4.0** includes `HealthMonitoring.Enabled`, `NotificationEmail` and `MissingHeartbeatMinutes`. New wizard files require an email or explicit opt-out; legacy files without this section remain opted out. Live alert firing/delivery still needs operator acceptance.

| Runtime App Service setting | Purpose |
|---|---|
| `EnableDefaultHealthChecks` | Defaults to `false` when absent. The installer explicitly writes `true` or `false` from `HealthMonitoring.Enabled`. Enabled importers independently check SQL/schema and request a fresh runtime-credential token immediately and every five minutes. |

Changing the runtime flag alone does not provision/remove Azure Monitor rules. Rerun the saved installer configuration for owned-rule reconciliation and allow the host to reload changed settings. Opt-out disables owned rule actions and active probes, not basic heartbeats or ordinary telemetry. Up to seven rules may bill; token success does not prove permissions or client-secret expiry, and the checks do not establish per-feed freshness. See [Health Alerts](Health%20Alerts#installer-managed-default-health-alerts-pending-release) for thresholds, costs, ownership and required live acceptance.

## Identity & authentication

| Setting | Purpose |
|---|---|
| `ClientID`, `ClientSecret`, `TenantGUID` | The **runtime** service principal used to call Microsoft Graph / Microsoft 365 and to authenticate to Azure resources via RBAC. The Teams calls import always needs `ClientSecret`, even with certificate authentication: its Graph subscription is created with it. **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)): the calls webhook's `clientState` is derived from `ClientSecret` instead of being the secret itself, and changing the secret makes the importer replace the calls subscription when it restarts with the new one. See [Teams and calls troubleshooting → Rotating the client secret](Teams%20and%20Calls%20Troubleshooting#rotating-the-client-secret). |
| `TenantDomain` | The tenant's `onmicrosoft.com` domain. |
| `AADInstance` | Microsoft Entra ID authority. Default `https://login.microsoftonline.com/`. |
| `KeyVaultUrl` | Key Vault that holds the runtime secret / certificate. |
| `UseClientCertificate` | `True` to authenticate the runtime account with a certificate instead of a client secret. See [Certificate authentication](Certificate%20Authentication). |
| `EnforcePortalRoles` | Web app only. Keep [portal role checks](Portal%20Permissions) on (absent or `true`). Only `false` turns checks off, giving every signed-in user Administration and See PII. **This can also expose retained Copilot conversations and names**, depending on the build. [Check the version differences](Portal%20Permission%20Verification#switching-enforcement-off-temporarily) before upgrading. The installer preserves this setting. |

### Azure SQL authentication (installer config)

These live in the **saved installer configuration file**, not in App Service settings. They are additive — a configuration file saved before they existed loads as SQL authentication, the behaviour it was saved with.

| Setting | Purpose |
|---|---|
| `SqlAuthMode` | `SqlLogin` (the zero value, and the default for older config files) or `EntraId`. Serialised **by name** — the literal string `EntraId`, not `Entra`. |
| `SQLEntraAdminLogin`, `SQLEntraAdminObjectId`, `SQLEntraAdminPrincipalType` | The Microsoft Entra administrator to set on a **newly created** SQL server. Optional — defaults to the installer's own service principal, which is the identity that must sign in to apply the schema upgrade. Azure allows exactly one Entra administrator per server. The **installer** only sets it while creating a server. You can replace it yourself in the Azure portal, but doing so evicts the installer's principal and breaks the next schema upgrade — use `SQLEntraDatabaseUsers` to hand out data access instead. |
| `SQLEntraDatabaseUsers` | Microsoft Entra users and groups given their own access to the database, as contained database users granted `db_owner`. Edited in the installer at **Azure Config → SQL database users…**. Each entry has a `Login` (UPN or group name, also used as the database user name), an optional `ObjectId` (resolved from the login via Microsoft Graph when blank — supply it if the app registrations cannot read the directory) and a `PrincipalType` of `User` or `Group`. Applied on every run, but only on a database using Entra ID authentication: SQL Server refuses to create external users over a SQL login. This is the supported way to let people query the data without reassigning the server's single Entra administrator. |
| `SQLServerAdminUsername`, `SQLServerAdminPasswordHash` | **Deprecated**, but retained and still used on the SQL-login path. Greyed out in the installer when Entra is selected. |

`SQLServerAdminPasswordHash` holds the SQL administrator password encrypted with the file's password, as the file holds both app registrations' client secrets. **Since Stable 1859** (schema 3.6.0, [PR #835](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/835)) they are encrypted in a stronger format that installers from 1857 and earlier can't read: see [Saved secrets and older installers](Installer%20Configuration%20Workspace#saved-secrets-and-older-installers-schema-360).

See [Security Model → Microsoft Entra ID for Azure SQL](SQL%20Entra%20Access#microsoft-entra-id-for-azure-sql) for how the App Service and Automation account are granted database access, and for the upgrade caveat.

## Cognitive Services (optional)

| Setting | Purpose |
|---|---|
| `CognitiveEndpoint` | Azure AI Language endpoint (sentiment / key-phrase / language detection). |
| `CognitiveKey` | Key for the above. Optional — when key auth is disabled the runtime falls back to Entra ID RBAC (`Cognitive Services User` role). |

<a id="prompt-categorisation-model-upcoming-optional"></a>
## Prompt categorisation model (optional)

These identify a task-specific Azure OpenAI/Foundry-compatible deployment; **they do not enable prompt processing**:

| Runtime App Service setting | Purpose |
|---|---|
| `FoundryPromptCategorisationEndpoint` | Approved HTTPS resource origin, e.g. `https://contoso.openai.azure.com/`; no path/query/credentials |
| `FoundryPromptCategorisationDeployment` | Model deployment, e.g. `prompt-categories` |
| `FoundryPromptCategorisationKey` | Optional protected resource key; otherwise the backend uses the runtime **client-secret** Entra credential and **Cognitive Services OpenAI User** |

The optional installer service writes endpoint/deployment and clears the key; disabling it clears **all three managed settings and the old aliases**, including manually supplied values. It does not delete the model resource or saved taxonomy/facts. Reapply a deliberate bring-your-own backend after such an upgrade, then verify readiness.

Former `FoundryPromptEndpoint` / `FoundryPromptDeployment` / `FoundryPromptKey` values are read only if **all three** new names are absent; namespaces are never mixed. Saved installer JSON uses the separate `FoundryPrompt*` fields, introduced in schema **3.2.0**; 3.3 added deployment type, 1854 wrote 3.4.0, **1856 and 1857 write 3.5.0**, and **1859 writes 3.6.0**, which changes only how the secrets are encrypted. See [Prompt categories](Prompt%20Categories#prerequisites-and-configuration) for durable consent, bounded costs, processing/retention and accuracy limits.

<a id="copilot-adoption-tenant-settings-upcoming"></a>
<a id="anonymous-usage-telemetry-optional-opt-in"></a>
## Anonymous usage telemetry

The importer reports anonymous, aggregate usage statistics to the project's [Telemetry Service](Telemetry%20Service) unless an administrator switches it off. The switch is the installer's **Allow anonymous usage reporting to help improve the product** option, under **Review & deploy**, which starts ticked. The importer checks the most recently applied configuration before each upload. No names, identities or content are sent; the [Telemetry Service](Telemetry%20Service#what-gets-sent-to-the-service) page lists exactly what is.

| Setting | Purpose |
|---|---|
| `StatsApiUrl` | Address of the Telemetry Service. Official release builds include it. |
| `StatsApiSecret` | Shared secret used to sign the telemetry payload. Official release builds include it. |
