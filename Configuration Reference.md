# Configuration reference

The **installer** writes core deployment settings. Some tuning/diagnostic settings are deliberately manual, and the score/taxonomy controls shipped in Stable 1852 are saved through the portal rather than as ordinary App Service flags. This page identifies those differences.

On a deployed solution the settings live on the **App Service → Configuration**:
- **Application settings** — the `appSettings` keys below.
- **Connection strings** — the SQL / Service Bus / Storage entries below.

When running locally they come from the project's `App.config` / `Web.config`. See also [Security & permissions model](Security%20Model) for how the secrets are protected, and [What data is collected](Data%20Collection) for what each import produces.

> Almost everything defaults to **opt-in / off**, so an unconfigured install will not start writing data unexpectedly.

## Connection strings

| Name | Purpose |
|---|---|
| `SPOInsightsEntities` | The analytics **SQL database** (Entity Framework). The single source of reporting data. Authenticates with **Microsoft Entra ID** when the string carries no `User ID` / `Integrated Security` / `Authentication=` keyword and the server is `*.database.windows.net` — otherwise a SQL login is used. See [Security Model → Microsoft Entra ID for Azure SQL](Security%20Model#microsoft-entra-id-for-azure-sql). |
| `ServiceBus` | Service Bus namespace (Teams **Calls** queue). Only present when the Calls import is enabled. Authenticated with Entra ID RBAC — the SAS key in the string is ignored. |
| `Storage`, `AzureWebJobsStorage`, `AzureWebJobsDashboard` | The storage account (WebJobs host, blob storage for logs and PowerShell SQL extensions, and the `AnalyticsState` Azure Table used for runtime state). [Message tracing](#message-tracing-optional-diagnostics), when it's on, saves its captures to a blob container here too. |


## Runtime state in Azure Table storage

Runtime state is stored in the existing storage account named by the `Storage` connection string. If you are upgrading from an older cache-backed release, see [Upgrading from a release that used Redis](Updating%20the%20solution#upgrading-from-a-release-that-used-redis). The table is **`AnalyticsState`** and is created automatically on first use. It is reached the same way as the audit-import blob checkpoint table, and as Redis was. The credentials in the `Storage` connection string (the storage account key the installer writes, or a SAS) are used as they are. If the storage account denies them, for example because shared-key access is disabled or the key has been rotated, the runtime service principal is used instead (RBAC). If the connection string has no credentials, the service principal is used directly. The runtime principal needs **Storage Table Data Contributor** on the storage account for that; the installer grants it, and **Storage Blob Data Contributor** does not grant table access.

On private-endpoint deployments, this uses the storage account's `table` private endpoint and the `privatelink.table.core.windows.net` DNS zone. The installer has created both since **Stable build 1716**; a private deployment last installed with an earlier build gets them when the installer is run again (see [Manual or binaries-only deployments](Updating%20the%20solution#manual-or-binaries-only-deployments) if you upgrade without it). No separate cache, role assignment, firewall rule or private DNS zone is required.

The table uses one partition per state type and one entity per value:

| PartitionKey | What it contains | Row keys / examples |
|---|---|---|
| `ImportSchedule` | Last-run and retry stamps for interval-gated imports. | `GraphUsersMetadataLastImported`, `GraphTeamsLastImported`, `GraphCopilotUsageReportsLastImported`, `GraphCopilotUsageReportsLastImported:UserCountTrend`, `GraphCopilotUsageReportsLastImported:UserCountSummary`, `GraphCopilotUsageReportsLastImported:UsageUserDetail`, `CopilotInteractionHistoryLastImported`, `CopilotStudioCreditsLastImported`, `AzureCostLastImported`, `UserActivityLastImported`, `UserActivityReportLastImported:<ReportLoaderName>`, `UserActivityReportNextAttemptUtc:<ReportLoaderName>`, `statsLastUploaded`, `telemetryAdoptionStatsLastRun`. From the next stable release after build 1846, `GraphCopilotUsageReportsLastImported:CoworkUsageUserDetail` is no longer used, and you can delete it: see [Known issues](Known%20Issues#daily-graphhttp-400-exceptions-for-getmicrosoft365copilotcoworkusageuserdetail). |
| `UserImport` | Microsoft Graph `/users/delta` checkpoint, plus the `UserGroupsFilter` and group membership it was taken under, so that a change to either makes the next import read the whole directory. | `UserDeltaCode-<tenant-id>-v2`, `UserDeltaCodeScope-<tenant-id>-v2`, `UserDeltaCodeScopeMembers-<tenant-id>-v2`, each with a suffix when Entra ID organisation types are configured. **Administration → User import** shows the checkpoint's exact row key. |
| `SentEmails` | One delta token per mailbox, plus the list of users with no mailbox: a header row (when the list was last rebuilt and how many pages hold it) and pages of up to 10,000 UPNs each. | `SentEmails-<UPN>`; `SentEmailNoMailboxUsers` (header), `SentEmailNoMailboxUsers:0`, `SentEmailNoMailboxUsers:1`, … (pages). |
| `TeamsChannels` | Per-channel Teams message delta tokens; builds with the optional channel budget also keep a separate scheduling cursor. | `<teamId>\|<channelId>`; `budget\|<teamId>` is fairness progress, not a Graph token. |
| `TeamsAuth` | Delegated refresh token for each Team authorised for Teams deep analytics. These are secrets protected by the storage account's access control. | Team id. |
| `CognitiveCache` | Azure AI Language results for Teams messages. Entries live for 24 hours; expired rows are ignored and purged. | SHA-256 hash of the analysed text. |
| `UserScopePurge` | The record of each **Administration → User scope** purge: its progress, counts and who started it. A finished purge's record is kept for 90 days. | `LatestJob`, `Job:<number>`, `Job:<number>:Cancel`. |
| `CopilotAuditBackfill` | The record of each **Administration → [Copilot audit backfill](Copilot#backfilling-older-copilot-history-preview)**: its window, progress, gaps and who started it, kept for 180 days after it last changed (the page shows only the latest). Plus one shared submission ledger, the backfills' Audit Search submissions in the last 24 hours and any pause, which every backfill counts against; it expires two days after its last update. | `LatestJob`, `Job:<number>`, `Job:<number>:Cancel`, `SubmissionLedger`. |
| `AgentCostDelegatedAuth` *(1852)* | The encrypted shared Copilot Studio billing connection/token cache. Treat the partition and backups as credentials. No in-memory credential fallback. | `Connection`, `Cache_<generation>`, `Error_<generation>`; see [billing connection](Agent%20Costs#connect-a-billing-administrator). |
| `CopilotAdoptionSettings` *(1852)* | Three score weights and three band thresholds, version and up to 50 administrator changes. | **`Current`**. Use the portal reset rather than deleting history. |
| `LeadershipCohort` *(1852)* | Settings, durable refresh request, latest outcome and bounded pages of internal SQL member IDs; no member UPN/name list. | `Settings`, `RefreshRequest`, `Snapshot`, `Members:a:000` / `Members:b:000`, … |
| `PromptCategories` *(1852)* | Durable processing opt-in/taxonomy versions and the newest ten operational run counters. No prompt/model text. | `current`, `taxonomy-<version>`, `runs`. Category facts themselves are in SQL. |

Each row stores the logical key in `Key` and the value in `Value` as plain text; timestamps use round-trip ISO 8601. Values longer than 32,000 characters, such as a page of the no-mailbox list, are gzip-compressed into `ValueGzipChunks` plus `ValueGzip0`, `ValueGzip1` and so on, still in one row. A row holds at most about 1 MB, which is why the no-mailbox list, the one value that can grow with the size of the tenant, is split into pages rather than kept in one row. Cached rows can have `ExpiresUtc`. Row keys are normally the same as the logical key, except Azure Tables' forbidden characters (`/`, `\`, `#`, `?`, control characters) and `%` are escaped as `%XX` — for example a guest UPN containing `#EXT#` becomes `%23EXT%23`. Keys over 255 characters are stored as `%%` plus the SHA-256 hash.

The installer always configures the `Storage` connection string. Without one (missing or empty; normally only a development setup), the web app and WebJobs still start, and keep this state in memory instead, just as they did when no Redis connection string was configured. In-memory state resets whenever the process restarts, so every restart brings a full user read and re-runs the interval-gated imports. The audit-import blob checkpoint is also held in memory, Teams deep analytics cannot be enabled (the Teams permissions page reports that Azure Storage is not configured), and a Copilot audit backfill can't be started. The WebJob log says so at startup: `No Storage connection string configured - using in-memory import cadence gating (resets when the WebJob restarts).`

### Forcing a re-import or retry by clearing state

Open the storage account in **Azure Storage Explorer** or the Azure portal's **Storage browser**, then go to **Tables → `AnalyticsState`**, filter by `PartitionKey`, and delete the row you want the importer to rebuild. Restarting the WebJob does **not** clear these rows; it only clears the in-memory developer fallback.

| Goal | Delete this row | Safer portal option |
|---|---|---|
| Run the Graph user metadata import on the next cycle | `PartitionKey = ImportSchedule`, `RowKey = GraphUsersMetadataLastImported` | None needed. |
| Force a full read of all users | `PartitionKey = UserImport`, `RowKey = UserDeltaCode-<tenant-id>-v2` | **Administration → User import → Clear checkpoint**. |
| Retry Copilot Studio credits sooner | In 1852 with a current/previous connection: `ImportSchedule` / `CopilotStudioCreditsLastImported_<current-generation>`. The unsuffixed key is for no connection history only. | Reconnect when indicated; a new connection permits a next-cycle retry. |
| Retry Azure cost import sooner | `PartitionKey = ImportSchedule`, `RowKey = AzureCostLastImported` | None. |
| Re-run one usage-report loader | `PartitionKey = ImportSchedule`, rows `UserActivityReportLastImported:<ReportLoaderName>` and, if present, `UserActivityReportNextAttemptUtc:<ReportLoaderName>` | None. |

The User import page now shows the table, partition and row key it clears, so administrators can audit or perform the same action manually.

### Fail-open and fail-closed are feature-specific

A Table outage is **not** universally a harmless cache miss:

| State/control | Behavior when unavailable |
|---|---|
| Ordinary cadence stamps | Fail open: an import can run again rather than being silently skipped |
| User delta checkpoint | A process without its last committed checkpoint defers the user import instead of starting an uncontrolled full crawl; inspect the checkpoint error |
| Delegated Teams/billing credentials | Do not substitute anonymous/app-only consumption credentials or pretend a durable connection exists |
| Copilot Adoption score settings | Mandatory: fail closed with `copilotAdoptionSettingsUnavailable` / 503, not changed/default scores |
| [Leadership state](Copilot%20Adoption%20Leadership%20Comparison#when-the-comparison-is-hidden) *(1852)* | Optional: one ten-second deadline for the complete storage read. Timeout/read failure withholds only the comparison (`unavailable` / `stateUnavailable`); a completed tenant summary/workbook remains available. No last-good or empty cohort presented as current |
| Prompt processing opt-in | Fail closed: unreadable/invalid or memory-only config cannot authorise model calls |
| Prompt run counters | Fail open for the main import; missing durable diagnostic history is not successful SQL fact confirmation |
| Global report filter | Stored in **SQL**, not `AnalyticsState`; unreadable/evaluation failure refuses scoped reports, not an unfiltered fallback |

The general no-Storage developer fallback is not a production governance substitute. In particular it cannot save prompt opt-in, tenant score settings, leadership configuration or billing credentials.

## What to import — `ImportJobSettings`

`ImportJobSettings` is a `;`-separated list controlling **which importers run**. Omitted flags default to `False`; order does not matter. Enable only the imports whose consent/governance prerequisites are ready.

For example, a Copilot/reporting deployment might choose:

```text
GraphUsersMetadata=True;Copilot=True;GraphCopilotUsageReports=True;GraphUsageReports=True
```

The following is a **full flag inventory, not a recommended value to copy blindly**:

```
ActivityLog=True;Copilot=True;GraphCopilotUsageReports=True;CopilotInteractionHistory=True;ImportPowerPlatform=True;ImportDlp=True;CopilotStudioCredits=True;AzureCostManagement=True;Agent365PackageCatalog=True;WebTraffic=True;GraphUsageReports=True;GraphTeams=True;GraphUsersMetadata=True;Calls=True;SentEmails=True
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
| `CopilotInteractionHistory` | **Copilot AI interaction history (prompt history).** Stores derived statistics only — never prompt or response text. See the warning below before enabling. | `AiEnterpriseInteraction.Read.All` (**explicit admin consent — not granted by the installer**), the `M365_COPILOT_BUSINESS_CHAT` service plan per user, and in practice `UserGroupsFilter` to scope it. |
| `Calls` | Teams call records (via the webhook + Service Bus queue). | `CallRecords.Read.All` + Service Bus. |
| `SentEmails` | Sent-email import from each user's `sentitems` folder. | `Mail.Read`. |
| `ImportPowerPlatform` | **Power Platform** workload — PowerApps, Power Automate, Power BI and Copilot Studio (all delivered via the `Audit.General` feed). **Opt-in / default off** (newer workload); when off these events are dropped at ingest and their staging merges don't run. Enabling it also subscribes the importer to `Audit.General`. | `ActivityFeed.Read`. |
| `ImportDlp` | **(Optional.)** Tenant-wide **Data Loss Prevention** policy activity from the separate `DLP.All` feed — Exchange Online, SharePoint/OneDrive and endpoint devices. **Not needed for Copilot DLP reporting**, which rides on the Copilot interaction records under `Copilot`. Safe to leave off. | `ActivityFeed.ReadDlp` — a **separate grant** from `ActivityFeed.Read`, with its own admin consent, **not granted by the installer**. |
| `CopilotStudioCredits` | Copilot Studio consumption/capacity from the licensing API, separate from Power Platform authoring/activity audit. **Consumption in 1852 is delegated only**, derived from attributed user/resource reads; capacity stays app-only. | [Billing administrator connection](Agent%20Costs%20Setup#consumption-connect-the-billing-administrator), delegated Power Platform consent and shared Storage/Table access; Power Platform Reader for app-only capacity. No app-only consumption fallback. |
| `AzureCostManagement` | **Daily Azure spend** from Microsoft Cost Management, for the scopes and meters you configure. Resource-scoped, so it can never be attributed per user. | `Cost Management Reader` on each scope (**not granted by the installer**) plus the `AzureCostScopes` app setting. See [Agent costs](Agent%20Costs). |
| `Agent365PackageCatalog` | **Available in 1852; off by default.** Daily catalog/aggregate usage snapshot, not billed usage. Missing metrics remain unknown; explicit null last-used means Never used. | `CopilotPackages.Read.All` with application admin consent, Agent 365 licence and global cloud. See [Agent 365 package catalog](Agent%20365%20Package%20Catalog). |

For a step-by-step permissions walkthrough and a rerunnable PowerShell script, see [Agent costs setup](Agent%20Costs%20Setup).

See [Prerequisites → Permissions](Prerequisites#permissions) for the full permission detail and [What data is collected](Data%20Collection) for the resulting data.

> **Removed in Stable build 1807: `GraphUserApps`.** Per-user Teams app-install tracking is gone — the flag is ignored if present, the import no longer exists, and `TeamsAppInstallation.ReadForUser.All` is no longer needed. Direct callers of `detail?category=app-installs` in User Data Lookup now receive **HTTP 400**. See [Data Collection → Per-user Teams apps tracking (removed)](Data%20Collection#per-user-teams-apps-tracking-removed).

> **Before enabling `CopilotInteractionHistory`:** the importer stores prompt *statistics* only, never prompt or response text. But if [Cognitive Services](#cognitive-services-optional) is also configured, prompt text is sent to Azure AI Language to extract language, sentiment and keywords — and an extracted keyword can amount to a whole short prompt. Treat that as a new egress path for prompt content and scope the import with `UserGroupsFilter`; it is tenant-wide otherwise.

> **Prompt categories, shipped in 1852, are a second, independent prompt-egress decision.** They use interaction history, not audit text, and require a durable portal opt-in plus a compatible model. Leaving Azure AI Language unconfigured does **not** disable Foundry categorisation. See [Prompt categories](Prompt%20Categories) before provisioning/enabling either enrichment.

> **`ImportDlp` is optional and safe to leave off.** It is **not** what powers the "DLP impact on Copilot" report — Copilot DLP blocks are carried on the Copilot interaction records themselves, so that report works with only the `Copilot` import and needs no DLP permission. `ImportDlp` adds the tenant-wide picture from the separate `DLP.All` feed, which can never be attributed to a Copilot agent. If you switch it on before an administrator has consented to `ActivityFeed.ReadDlp`, the importer logs a warning, skips that one feed and **every other workload keeps importing normally**. See [Prerequisites → Data Loss Prevention import is optional](Prerequisites#data-loss-prevention-import-is-optional-and-is-not-what-powers-copilot-dlp-reporting).

## Default health monitoring (pending release)

Merged into `dev` in [PR #760](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/760), but not yet released. The saved installer `HealthMonitoring` section controls `Enabled`, `NotificationEmail` and `MissingHeartbeatMinutes`. New wizard files require an email or explicit opt-out; legacy files without this section remain opted out.

| Runtime App Service setting | Purpose |
|---|---|
| `EnableDefaultHealthChecks` | Defaults to `false` when absent. The installer explicitly writes `true` or `false` from `HealthMonitoring.Enabled`. Enabled importers independently check SQL/schema and request a fresh runtime-credential token immediately and every five minutes. |

Changing the runtime flag alone does not provision/remove Azure Monitor rules. Rerun the saved installer configuration for owned-rule reconciliation and allow the host to reload changed settings. Opt-out disables owned rule actions and active probes, not basic heartbeats or ordinary telemetry. Up to seven rules may bill; token success does not prove permissions or client-secret expiry, and the checks do not establish per-feed freshness. See [Health Alerts](Health%20Alerts#installer-managed-default-health-alerts-pending-release) for thresholds, costs, ownership and required live acceptance.

## Identity & authentication

| Setting | Purpose |
|---|---|
| `ClientID`, `ClientSecret`, `TenantGUID` | The **runtime** service principal used to call Microsoft Graph / Microsoft 365 and to authenticate to Azure resources via RBAC. |
| `TenantDomain` | The tenant's `onmicrosoft.com` domain. |
| `AADInstance` | Azure AD authority. Default `https://login.microsoftonline.com/`. |
| `KeyVaultUrl` | Key Vault that holds the runtime secret / certificate. |
| `UseClientCertificate` | `True` to authenticate the runtime account with a certificate instead of a client secret. See [Certificate authentication](Certificate%20Authentication). |
| `EnforcePortalRoles` | Web app only. Whether the portal checks its app roles, `Portal.Administration` and `Portal.SeePII` (from Stable build 1846). Enforced unless the value is `false`: an absent, empty or misspelt value keeps enforcement on. `false` gives every signed-in user both permissions — a temporary measure while you assign the roles. Not written by the installer, and kept when you re-run it. See [Portal permissions](Portal%20Permissions#switching-enforcement-off-temporarily). |

### Azure SQL authentication (installer config)

These live in the **saved installer configuration file**, not in App Service settings. They are additive — a configuration file saved before they existed loads as SQL authentication, the behaviour it was saved with.

| Setting | Purpose |
|---|---|
| `SqlAuthMode` | `SqlLogin` (the zero value, and the default for older config files) or `EntraId`. Serialised **by name** — the literal string `EntraId`, not `Entra`. |
| `SQLEntraAdminLogin`, `SQLEntraAdminObjectId`, `SQLEntraAdminPrincipalType` | The Microsoft Entra administrator to set on a **newly created** SQL server. Optional — defaults to the installer's own service principal, which is the identity that must sign in to apply the schema upgrade. Azure allows exactly one Entra administrator per server. The **installer** only sets it while creating a server. You can replace it yourself in the Azure portal, but doing so evicts the installer's principal and breaks the next schema upgrade — use `SQLEntraDatabaseUsers` to hand out data access instead. |
| `SQLEntraDatabaseUsers` | Microsoft Entra users and groups given their own access to the database, as contained database users granted `db_owner`. Edited in the installer at **Azure Config → SQL database users…**. Each entry has a `Login` (UPN or group name, also used as the database user name), an optional `ObjectId` (resolved from the login via Microsoft Graph when blank — supply it if the app registrations cannot read the directory) and a `PrincipalType` of `User` or `Group`. Applied on every run, but only on a database using Entra ID authentication: SQL Server refuses to create external users over a SQL login. This is the supported way to let people query the data without reassigning the server's single Entra administrator. |
| `SQLServerAdminUsername`, `SQLServerAdminPasswordHash` | **Deprecated**, but retained and still used on the SQL-login path. Greyed out in the installer when Entra is selected. |

See [Security Model → Microsoft Entra ID for Azure SQL](Security%20Model#microsoft-entra-id-for-azure-sql) for how the App Service and Automation account are granted database access, and for the upgrade caveat.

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

Former `FoundryPromptEndpoint` / `FoundryPromptDeployment` / `FoundryPromptKey` values are read only if **all three** new names are absent; namespaces are never mixed. Saved installer JSON uses the separate `FoundryPrompt*` fields, introduced in schema **3.2.0**; the 1852 installer writes **3.3.0**, adding Azure OpenAI deployment type. See [Prompt categories](Prompt%20Categories#prerequisites-and-configuration) for durable consent, bounded costs, processing/retention and accuracy limits.

<a id="copilot-adoption-tenant-settings-upcoming"></a>
## Copilot Adoption tenant settings

In Stable 1852, only **50/30/20 weights** and **25/50/75 band thresholds** are editable, with validation and durable conditional saves. Active-day targets, habit buckets, reclaim rules, Cowork tiers, agent/row caps are not this editor's controls; expanded settings remain unreleased. See [Changing the score weights and adoption levels](Copilot%20Adoption%20User%20Guide#changing-the-score-weights-and-adoption-levels).

Configured storage has a **ten-second linked deadline** for each settings read/save/reset, covering lazy Table opening, reads and the conditional write, including SDK retries. It is not a ten-second budget for the whole analysis. Unavailable settings still refuse the request with **503**, even when an analysis is cached; neither cached nor default scores bypass that check. This is one point read per report request, not per person or analysis step. Caller cancellation stays cancellation and does not cancel shared analysis another caller is using. After a timed-out save, **read the current settings and history before retrying**: a lost acknowledgement is not proof that nothing was saved. No new app setting controls this deadline.

### Unreleased expanded controls

Merged into `dev` in [PR #755](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/755) for #683/#684, this extends the same tenant-wide Administration editor; **these controls are not yet released and are not in Stable 1852**. It retains the existing versioned Azure Table store, conditional saves, history, reset and settings-sensitive analysis cache. It adds no installer configuration schema or database migration. Older saved settings receive the existing calculation defaults for added fields rather than silently changing scores.

| Group | Unreleased editable controls and safeguards |
|---|---|
| Engagement targets | Frequency ratio and working days per week; depth target and minimum active days; breadth target. The editor previews the active-day target for a 28-day period |
| Habit frequency | Ordered Moderate/Frequent/Daily active-day boundaries within the fixed 28-day normalization; names and normalization are not editable |
| Licence opportunity | Recommendation score, minimum proven-demand days and four percentage weights totalling 100 |
| Cowork readiness | Independent workload/fluency thresholds, regular-use minimum days and its own four percentage weights totalling 100. These do not become engagement band thresholds |
| Agent lifecycle | Review/retirement inactivity, newness and minimum users. Review precedes retirement; newness is 1–118 days and strictly shorter than retirement. The minimum stays at or above three users |
| Seat reclaim | Grace period, with explicit confirmation for saves or resets that change it. This changes recommendations, never removes a licence automatically |
| Segment privacy | Minimum group size may increase but cannot fall below five seats |

Effective custom rules appear in report method/help, customisation notices and workbook settings. A save applies to the next requested analysis/export; an already-open report keeps the rules it was calculated with until refreshed. The editor, help and validation are supplied in English and Spanish. History/query windows and performance row caps remain fixed.

**Activation is not implemented by this change.** There is no editable or persisted activation-window tenant setting, and the API rejects that field rather than accepting a no-op that changes audit/cache/customisation state. Operational activation requires a separately defined first-observed seat-tenure feature, including seeded holdings and reassignment semantics. Account creation and period-clipped seat-held days are not substitutes. That part of #684 remains outstanding.

## Anonymous usage telemetry (optional, opt-in)

| Setting | Purpose |
|---|---|
| `StatsApiUrl` | Endpoint of the [Telemetry Service](Telemetry%20Service) to report anonymous, opt-in usage stats to. Leave blank to disable. |
| `StatsApiSecret` | Shared secret used to sign the telemetry payload. |

No tenant data is ever sent — see [Telemetry Service](Telemetry%20Service).

## Tuning & advanced

These are rarely changed. Most are set by the installer or left at their defaults.

| Setting | Default | Purpose |
|---|---|---|
| `MetadataRefreshMinutes` | `1440` minutes (24 hours) | SharePoint page-metadata refresh/cache cadence; the setting's unit is minutes. See [Product notes](Product%20Notes#configuring-update-cadence). |
| `ChunkSize` | `1.00:00:00` (1 day) | Time window per Activity API download chunk. |
| `DaysBeforeNowToDownload` | 6 | How many days back the activity importer downloads on each run. |
| `ReadHitsDaysBeforeToday` | (unset) | How many days back to start reading web-traffic hits from Application Insights. Can also be passed via the `-readHitsDaysBeforeToday` command-line argument. |
| `TimeChunkOverlapMinutes` | 5 | Overlap between time chunks to avoid missing events at boundaries. |
| `MaxSummaryFetchConcurrency` | `8` | Parallelism when fetching usage-report summaries. |
| `ForceUsageReportsImport` | off | Forces a usage-reports import even if one ran recently (diagnostics). |
| `ContentTypesListAsString` | `Audit.SharePoint` | Which Office 365 Management Activity API content types to subscribe to. |
| `ResolveCopilotResourceMetadata` | `True` | Resolve Copilot **file/meeting** metadata (file name/site, meeting name/date) from the Graph. Set `False` to keep only Copilot **agent** metadata (agent id/name/type, cost, messages, accessed resources) and skip the per-event Graph resolution — this removes serial, network-bound calls from the save path when only Copilot **agent-level** reporting is needed. Optional; not written by the installer. |
| `AUDIT_PERBATCH_DEDUP_CACHE` | off | **Safety valve.** The audit importer builds its "already-processed" dedup cache **once per cycle** by default. Set `true` to revert to the older **per-batch** rebuild (much slower and higher memory on large tenants). Optional; not written by the installer. |
| `UserGroupsFilter` | (unset) | Restrict every import to the direct members of named Entra ID groups. See [Restricting imports to Entra groups](#restricting-imports-to-entra-groups-usergroupsfilter). |
| `WebAppURL` | (set by installer) | Public URL of the admin/website app service. |
| `AppInsightsConnectionString` | (set by installer) | Application Insights connection string used for the solution's own logging/telemetry. |
| `AppInsightsContainerName` | (set by installer) | The Application Insights resource the AITracker web-traffic data is read from. |

### Restricting imports to Entra groups (`UserGroupsFilter`)

Set `UserGroupsFilter` to import data only about the members of particular Entra ID groups - a Copilot pilot, a region, a business unit. Leave it unset, or set it to `*`, to import everyone.

**Value.** One or more group names or group object IDs, separated by `;`. A `*` inside a name is a wildcard, and names match case-insensitively.

| Example | Selects |
|---|---|
| `Copilot pilot` | Members of the group whose display name is exactly `Copilot pilot`. |
| `00000000-0000-0000-0000-000000000000` | Members of the group with that object ID. |
| `Pilot*;Contoso Sales` | Members of every group whose name starts with `Pilot`, and of `Contoso Sales`. |

**Who counts as a member.** Direct user members of the matched groups only. Members of a nested group are **not** included, and neither are devices, service principals or other non-user members.

**What it applies to.** Every import that records something about a person:

| Import | Under a filter |
|---|---|
| User directory (user details and licences) | Only members are added to or updated in the users table. A manager who is not a member is not recorded. |
| Audit log (SharePoint, Copilot, Power Platform, DLP) | Events by anyone else are skipped. |
| Microsoft 365 usage reports, and the Copilot per-user usage report | Rows for anyone else are skipped. Concealed (de-identified) rows can't be matched to anyone, so they are skipped too. |
| Copilot AI interaction history | Only members are read. |
| Sent emails | Only members' mailboxes are read. |
| Teams calls | A call is kept when anyone on it is a member. Everyone else on it is stored as the anonymous **Unknown User**, and none of their feedback is kept. A call with no members on it is not stored. |
| Teams crawl | Only members are recorded as team owners and members. Channel messages and reactions by anyone else are left out of the channel statistics. |
| Web traffic (Application Insights) | Page views, clicks, searches and page exits by anyone else are not stored, and neither are their page comments and likes. The page itself is still recorded. |
| Copilot Studio per-user credits | Rows for anyone else are not stored. The per-agent and capacity totals stay tenant-wide. |

Tenant-wide reports with no per-person rows - the Copilot summary and trend reports, Yammer group activity, SharePoint site usage - are not affected.

**How the groups are resolved.** Each web job reads the groups' members from Microsoft Graph, which needs `Group.Read.All` (see [Prerequisites](Prerequisites#microsoft-graph--microsoft-365-api-permissions-application)). It does so when it starts and then about once an hour, and every import in that web job uses the same list. Each cycle logs how many people are in scope.

- **A filter that matches no group** means **nobody is in scope**: no per-person data is imported, and a warning is logged every cycle. Check the group names.
- **If the groups can't be read** - a missing permission, or a failed or throttled request - the imports carry on with the last list that did resolve. If none has resolved since the web job started, they import **everyone** and log an error every cycle until the groups can be read: a failure never stops the imports. The **Copilot AI interaction history** import is the exception, and imports **nobody** instead.

**Changing the filter.** Changing the setting restarts the web jobs and the web app. The next user-directory import then reads the whole directory, so the people the new filter lets in are added. People who join a group later are added by a full re-read of the directory, at most once a day. The restart also stops a [purge](Web%20Portal#purging-people-outside-the-scope) that is running; start it again to purge against the new filter.

**Not retroactive.** Data imported before the filter was set, or about people who have since left its groups, stays in the database: setting the filter doesn't delete it. To remove it, use **Administration → User scope** in the web portal - see [The web portal → Purging people outside the scope](Web%20Portal#purging-people-outside-the-scope).

## Reducing importer CPU usage (aggressiveness)

The two importer WebJobs (`Office365ActivityImporter` and `AppInsightsImporter`) run **continuously** on the **same App Service plan** as the website (Basic **B1** = 1 vCPU by default, **B2** in production). Each WebJob wakes on a fixed cycle and, by default, fans work out across many threads — so on a small plan you can see short bursts of **100% CPU**, which may trip tenant CPU alerts.

These settings let you trade a little import speed for **lower, steadier CPU** without losing freshness on the data that needs it. **Audit events and web-traffic hits keep their normal cycle cadence at every level** — only the burst concurrency (and, at `Gentle`, the cycle pause) change. The other Graph imports (user metadata and the Teams crawl) change very little intraday, so at `Balanced` and `Gentle` they are gated to run **once a day** instead of every cycle. At the default `High` they still run every cycle.

All of these are **optional** — they are *not* written by the installer. To change them, add the key on **App Service → Configuration → Application settings** and restart the WebJobs.

### `ImportAggressiveness` — one-setting preset

| Value | Audit-load threads | Cycle pause | Non-fresh Graph imports* | Effect |
|---|---|---|---|---|
| `High` **(default)** | 20 | 10 min | every cycle | Fastest, highest peak CPU — full pre-feature behaviour. |
| `Balanced` | 8 | 10 min | daily (24h) | Modestly eased; a good first step if the plan runs hot. |
| `Gentle` | 3 | 20 min | daily (24h) | Lowest CPU; imports take longer but stay well below 100%. |

*\*Non-fresh Graph imports = user metadata and the Teams crawl. Audit events and web-traffic hits keep their normal cycle cadence at every level.*

> **The default is `High`**, which is the original behaviour — upgrading does **not** quietly slow your imports down. If the App Service plan is running hot, set `ImportAggressiveness=Balanced` (or `Gentle` for the quietest footprint); nothing changes until you do.

### Individual overrides

Any of these override the value the preset would otherwise supply:

| Setting | Default | Purpose |
|---|---|---|
| `MaxAuditReportLoadConcurrency` | preset (High 20 / Balanced 8 / Gentle 3) | Max parallel threads used to full-load audit reports from the Activity API. The main per-cycle CPU lever. |
| `ImportCyclePauseMinutes` | preset (High/Balanced 10 / Gentle 20) | Minutes a WebJob waits between import cycles. |
| `GraphMetadataImportIntervalHours` | preset (High 0 / Balanced 24 / Gentle 24) | Minimum hours between the **static** non-fresh imports (user metadata). `0` = run every cycle. |
| `GraphTeamsImportIntervalHours` | preset (High 0 / Balanced 24 / Gentle 24) | Minimum hours between **Teams** crawls. Separate from the above because Teams analytics (channel messages/reactions) is fresher — lower it to keep Teams current without un-gating the static imports. `0` = run every cycle. |
| `ForceGraphMetadataImport` | off | One-off: bypass the gate for **all** of the non-fresh Graph imports on the next cycle(s). See [Forcing a re-import](#forcing-a-re-import-clearing-the-last-run-flags). |
| `ImportStartStaggerMinutes` | `0` (disabled) | One-off delay before the hits WebJob's first cycle, so the two WebJobs don't peak on the shared plan at the same time. A good starting point is **half the cycle pause**. |
| `MaxSqlCommitConcurrency` | preset (High 20 / Balanced 8 / Gentle 3) | Max parallel SQL commit operations. Lower this first if the **database** is the bottleneck rather than the App Service. |

> The gate's "last run" timestamps are stored in `AnalyticsState` (`PartitionKey = ImportSchedule`), so the gate survives WebJob restarts. Storage read/write failures are **fail-open** — a storage blip never skips an import.

### Teams channel-work budget (pending release)

Merged into `dev` in [PR #760](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/760), but not yet released.

`TeamsMaxChannelsPerTeamPerCycle` is an optional advanced installer JSON root property and App Service application setting. **`0` or an absent setting preserves the existing all-channel crawl.** A positive integer limits deep message reads to that many channels per Team per Teams-import cycle. The wizard preserves this JSON setting but has no separate visual control. Malformed, negative or overflowing non-blank runtime values are configuration errors, not an instruction to turn the budget off.

The importer stops **between channels**, saves SQL, commits completed channel delta tokens, and then saves round-robin progress in `AnalyticsState` / `TeamsChannels`. Deferred channels retain their Graph tokens and receive later slots, including after restart or channel enumeration changes. A normal budget stop does not split a channel or routinely replay its additive statistics.

This is **not** a hard time, page-count or peak-memory bound. One noisy channel can still reach the existing root/reply paging caps; membership, tabs and metadata work are not separately capped. An incomplete channel or a genuine SQL/checkpoint failure retains the pre-existing at-least-once/additive-replay risk. The budget does not make those operations exactly once.

Before a pilot, balance load against freshness: a full sweep takes about `ceil(channel count / limit) × actual Teams-import interval`. With a fictional 1,000 channels, limits of 8 and 32 need approximately 125 and 32 cycles respectively; **these are illustrative pilot values, not approved defaults**. At a 24-hour Teams-import interval that trade-off can be unacceptable. Longer sweeps also increase Graph delta-expiry risk.

Use one importer and an authorised synthetic pilot before choosing a production value. Watch `TeamsChannelBudgetExhausted` (work deferred), `TeamsChannelReadIncomplete` (old checkpoint retained), `TeamsChannelGraphFailure` (actual request failure) and `TeamsChannelBudgetProgressSaved` (persistence boundary). Restart/recycle the importer after changing application settings. Set the value back to `0` to restore the prior crawl. No SQL migration is required.

### Copilot import pacing

The two optional Graph-based Copilot imports are paced separately from `ImportAggressiveness`, because both are expensive per user and neither needs to be fresh by the hour.

| Setting | Default | Purpose |
|---|---|---|
| `GraphCopilotUsageReportsIntervalHours` | `24` | Minimum hours between [Copilot usage report](#what-to-import--importjobsettings) imports. `0` runs every cycle. Microsoft publishes these daily, so there is nothing to gain from going faster. |
| `CopilotInteractionHistoryIntervalHours` | `24` | Minimum hours between Copilot prompt-history imports. `0` runs every cycle. |
| `CopilotInteractionHistoryMaxUsersPerCycle` | `500` | **The main safety valve.** The interaction-history endpoint is **one HTTP call per user**, so an unscoped tenant-wide run at the 200,000-user design target would be 200,000 Graph calls per cycle. The import stops at this many users and resumes where it left off next cycle. Scope it properly with `UserGroupsFilter` as well. |
| `CopilotInteractionHistoryMaxDaysBackOnFirstRun` | `30` | How far back to reach for a user the importer has never seen. Bounds the initial backfill. |
| `CopilotInteractionHistoryEmptyUserBackOffHours` | `72` | How long to wait before re-checking a user who returned nothing — typically someone without the `M365_COPILOT_BUSINESS_CHAT` service plan. Stops the import spending its per-cycle budget on users who will never have data. |
| `SentEmailNoMailboxRetryHours` | `24` | How long to wait before retrying a user whose mailbox could not be read by the optional [sent-email import](#what-to-import--importjobsettings). |

### Environment-variable switches

Two further controls are read from the **environment** rather than from the settings above (`AUDIT_PERBATCH_DEDUP_CACHE` in the previous table is the third). On App Service, application settings are surfaced as environment variables, so you still set them under **Configuration → Application settings**.

| Variable | Default | Purpose |
|---|---|---|
| `AUDIT_MAX_CONCURRENT_SAVES` | `1` (strictly serial) | How many audit batches may commit in parallel. `1` is the original serial path against the single shared staging table; **above 1** each save builds its own sharded staging table and only the shared-table writes (the merge and the metadata pass) stay serialised. Anything that is not a whole number greater than 1 — unset, blank, non-numeric, zero or negative — leaves the serial default. **Validate in a non-production environment before using it.** |
| `AI_USAGE_REPORT_SAVE_DIAGNOSTICS` | off | Opt-in, privacy-safe per-stage diagnostics for the daily usage-report save path, emitted to Application Insights. Accepts a truthy value (e.g. `true`/`1`). Off by default and a no-op when unset, so the hot path keeps its normal cost. |

### Forcing a re-import (clearing the last-run flags)

The non-fresh Graph imports run only once per their interval. To force them to run again **now**, use one of these options:

1. **Config flag (recommended for user metadata and Teams).** Set `ForceGraphMetadataImport=true` on **App Service → Configuration**, let one import cycle run, then set it back to `false` (or remove it). While `true` it bypasses the gate every cycle.
2. **Delete the relevant `AnalyticsState` row.** Open the solution storage account in Azure Storage Explorer or the Azure portal Storage browser, go to **Tables → `AnalyticsState`**, filter for `PartitionKey = ImportSchedule`, and delete the row you want to re-run, such as `GraphUsersMetadataLastImported`, `GraphTeamsLastImported` or `UserActivityLastImported`. See [Runtime state in Azure Table storage](#runtime-state-in-azure-table-storage) for the full row list.

Restarting the WebJob does **not** clear persisted table state.

If CPU is still a concern at `Gentle`, the other lever is to **scale the App Service plan up** (e.g. B2/B3 or a Standard tier with more vCPUs) — see [Architecture and costs](Architecture%20and%20Costs).


## Agent costs (optional)

Settings for the two agent-cost imports. Only meaningful when `CopilotStudioCredits` / `AzureCostManagement` are enabled in `ImportJobSettings`. Full guidance, including the permission grants both need, is in [Agent costs](Agent%20Costs).

| Setting | Default | Purpose |
|---|---|---|
| `CopilotStudioCreditsIntervalHours` | `24` | Minimum hours between Copilot Studio credit imports. `0` = every cycle. |
| `CopilotStudioCreditsTrailingWindowDays` | `7` | Days re-read each run so restated usage days are corrected. **Capped at 180** — the import makes at least one request *per day* in the window, so this is a direct multiplier on request count. |
| `AzureCostScopes` | *(none)* | **Required for the Azure import**, which otherwise declines to run rather than guessing a subscription. `;`-separated Cost Management scopes, e.g. `/subscriptions/00000000-0000-0000-0000-000000000000`. |
| `AzureCostMeterFilterValues` | *(none)* | `;`-separated values to filter to. **Empty imports every meter at the scope** — deliberately, so you can discover what your agent spend is called, then narrow. |
| `AzureCostMeterFilterDimension` | `ServiceName` | Which dimension the filter matches. `MeterCategory` and `Meter` are the other sensible choices. Filtering is *not* limited by the grouping cap below. |
| `AzureCostGroupBy` | `ResourceId;Meter` | Which dimensions to group by. **Cost Management allows at most two** and rejects a query with more, so anything beyond the first two is ignored with a warning. `ResourceId` is the default because the subscription and resource group can be recovered from it. |
| `AzureCostTrailingWindowDays` | `5` | Minimum days re-read each run. The import automatically reaches further back while an older billing period is still open, so figures stop being marked "estimate" once Azure closes the period. |
| `AzureCostIntervalHours` | `24` | Minimum hours between Azure cost imports. |

> Credit cadence uses the current connection-generation suffix in 1852 with a current/previous connection; Azure still uses `ImportSchedule` / `AzureCostLastImported`. Clear only the matching row if needed. Restarting does **not** clear Table state; see [Forcing a retry](#forcing-a-re-import-or-retry-by-clearing-state).

## Message tracing (optional diagnostics)

Settings for [message tracing](Troubleshooting#message-tracing), which saves the API responses that match a pattern to Azure Blob storage so you can see exactly what Microsoft returned. It is off unless `MessageTraceMatch` is set.

Only the **Office365ActivityImporter** web job reads these settings, once, when it starts; the web app and the AppInsightsImporter web job ignore them. Set them on the solution's App Service, like the rest of this page. Saving app settings restarts the web jobs, so a change takes effect straight away.

The installer doesn't write these settings, and it keeps them when you re-run it: it preserves every app setting it doesn't manage, and its log names them (*"Preserved … existing app setting(s) the installer does not manage: …"*). An upgrade therefore doesn't switch tracing off; remove `MessageTraceMatch` yourself.

| Setting | Default | Purpose |
|---|---|---|
| `MessageTraceMatch` | *(none)*: off | Turns message tracing on. One or more patterns separated by `;`, each matched against the **whole** JSON response body, ignoring case. `*` matches any run of characters and `?` one character, so put `*` at both ends to find text anywhere, such as `*00000000-0000-0000-0000-000000000000*`. Each pattern needs at least four characters that aren't `*` or `?`; if one doesn't, tracing stays off. Empty or missing turns tracing off. |
| `MessageTraceContainer` | `message-traces` | The private blob container that receives the captures, in the storage account named by the `Storage` connection string. It must be a valid container name: 3–63 lowercase letters, digits and hyphens, starting and ending with a letter or digit, with no two hyphens together. If it isn't, tracing stays off. |
| `MessageTraceMaxBodyBytes` | `33554432` (32 MB) | Responses larger than this are skipped. The most it can be is `268435456` (256 MB); a higher value is treated as 256 MB. |
| `MessageTraceMaxPerHour` | `500` | The most captures saved in a clock hour (UTC) by each running importer; later matches are dropped until the next hour. |

A value for either of the last two that isn't a whole number greater than zero leaves the default.
