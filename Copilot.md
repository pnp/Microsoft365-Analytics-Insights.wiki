# Copilot Analytics

Microsoft 365 Copilot is the area this solution goes deepest on. This page is the **reference for the Copilot data itself** — what is tracked, how it is collected, when it arrives, and which tables it lands in.

## The Copilot section

| Page | What it is for |
|-|-|
| **Copilot analytics** (this page) | What Copilot data the engine collects, the import schedule, credit estimation, prompt history, DLP impact and the database tables. |
| **[Copilot Adoption Tool](Copilot%20Adoption%20Tool)** | The specification for the Copilot Adoption area of the portal — what every figure means and the rules a new feature has to satisfy. |
| **[Copilot Adoption – User Guide](Copilot%20Adoption%20User%20Guide)** | The practical walkthrough: deciding who keeps a licence, who should get one, and where to spend enablement effort. |
| **[Agent costs](Agent%20Costs)** | Copilot Studio credits and Azure spend per agent — what Microsoft charges you, and for what. |

Copilot data also shows up elsewhere: [what data is collected](Data%20Collection#copilot-events) lists the Copilot feeds alongside every other workload, and the [database schema](Database%20Schema#copilot) documents the tables in full.

### On this page

* [Data source](#data-source) and [import schedule](#import-schedule)
* [What is tracked](#what-is-tracked) — chat, file and meeting interactions
* [Accessed resources](#accessed-resources), [interaction contexts](#interaction-contexts) and [AI system plugins](#ai-system-plugins)
* [Credit estimation](#credit-estimation), [app hosts](#app-hosts) and [custom agent detection](#custom-agent-detection)
* [Copilot usage reports](#copilot-usage-reports) — Microsoft's own official figures, from Graph
* [Copilot AI interaction history](#copilot-ai-interaction-history-prompt-history) — prompt statistics, sentiment and keywords
* [DLP impact on Copilot](#dlp-impact-on-copilot), including the [Copilot governance signals](#copilot-governance-signals) — jailbreak and XPIA rates, labelled content, models and plugins
* [Database tables](#database-tables) and [required permissions](#required-permissions)

---

## Data Source

Copilot events are collected from the **Office 365 Management Activity API** using the `Audit.General` content type. The workload identifier is `Copilot`.

Reference: <https://learn.microsoft.com/en-us/office/office-365-management-api/copilot-schema>

For Copilot events to be imported, the **`Copilot` flag must be enabled in `ImportJobSettings`** (it is **off** by default). That is what subscribes the importer to the `Audit.General` feed — the installer derives `ContentTypesListAsString` from the flags you tick, and `Audit.General` is only added when `Copilot` or `ImportPowerPlatform` is on. Enabling `ActivityLog` alone subscribes to `Audit.SharePoint` and will **not** bring in any Copilot data.

## Import Schedule

Copilot events are imported as part of the **Office365ActivityImporter** web-job. This runs continuously:

- Each import cycle scans the Activity API for events from the last several days (configured by `DaysBeforeNowToDownload`, default 6 days).
- After each cycle completes, the web-job waits **10 minutes** before starting the next cycle.
- Events already processed are skipped (tracked via the `ignored_audit_events` table).

There is typically a **2–3 day delay** between a Copilot interaction occurring and the event appearing in the Activity API.

## What is Tracked

Every Copilot interaction generates one audit event. The engine categorises each event into one of three types based on the interaction context:

### 1. Chat-Only Interactions

When a user interacts with Copilot without any file or meeting context (e.g. a general question in Teams chat or Bing).

| Field | Description |
|-|-|
| Date/time | When the interaction occurred (UTC). |
| User | The user who initiated the interaction. |
| App host | Which Copilot surface was used (e.g. Teams, Word, Excel, Outlook, Bing, M365App, etc). |
| Agent | The Copilot agent involved, if any. Includes whether it is a custom agent (extracted from `AppIdentity`). |
| Accessed resources | Documents and data sources Copilot referenced to generate the response (see below). |
| Contexts | Every context attached to the interaction — where the user was when they used Copilot (see [Interaction contexts](#interaction-contexts)). |
| Messages | Message IDs and reported sizes for **both** the user prompt and the Copilot response. **Neither prompt nor response text is stored** — only the identifier, the size, and a flag recording which of the two it is. |
| AI models used | Names of AI models involved (e.g. `DEEP_LEO` for deep reasoning), together with the reported model provider and version. |
| AI system plugins | Which plugins/connectors grounded the answer (e.g. web search). |
| Thread ID | Identifier of the Copilot conversation thread, so interactions can be grouped into conversations. |
| Client region | The user's region at the time of the interaction (e.g. `US`). |
| Copilot log version | Version of the Copilot audit schema the record was emitted with. |
| Credit estimate | Estimated Copilot Credits consumed, with a breakdown by category. |

### 2. File Interactions

When Copilot is used in the context of a specific file (e.g. summarising a Word document, generating a slide in PowerPoint).

All fields from chat-only, plus:

| Field | Description |
|-|-|
| File name | Name of the file. |
| File extension | File type (docx, pptx, xlsx, etc). |
| URL | Full URL of the file. |
| Site | SharePoint site collection URL where the file resides. |

File metadata is resolved via the **Microsoft Graph API** using the context ID from the audit event.

### 3. Meeting Interactions

When Copilot is used during a Teams meeting (e.g. generating meeting notes or a summary).

All fields from chat-only, plus:

| Field | Description |
|-|-|
| Meeting name | Subject of the online meeting. |
| Meeting ID | Graph identifier for the meeting. |
| Meeting created date | When the meeting was originally created (UTC). |

Meeting metadata is resolved via the **Microsoft Graph API** (`/users/{id}/onlineMeetings`).

## Accessed Resources

For any interaction type, Copilot may reference documents and data sources to generate a response. Each accessed resource is tracked with:

| Field | Description |
|-|-|
| Resource ID | Identifier of the accessed resource. |
| Resource name | Display name of the resource. |
| Site URL | SharePoint site URL of the resource (if applicable). |
| Resource type | Type of resource (e.g. file, email, chat message). |
| Action | What Copilot did with the resource — e.g. `Read`, `Written`. A single interaction can both read and write the same document, and those are recorded as separate rows. |
| List item unique ID | The SharePoint list item unique ID backing the resource, where the payload supplies one. |
| Sensitivity label | Microsoft Purview sensitivity label ID, if one is applied to the resource. |

## Interaction contexts

A Copilot interaction carries a *context* collection describing where the user was — a document, a Teams meeting, a channel, a chat. The engine resolves at most **one** file context and **one** meeting context into `copilot_event_files` / `copilot_event_meetings` for reporting.

Every context is additionally recorded verbatim in `copilot_event_contexts`, so nothing is lost when an interaction has several:

| Field | Description |
|-|-|
| Context reference | The context identifier — typically a document URL or a Teams thread ID. |
| Context type | e.g. `docx`, `TeamsMeeting`, `TeamsChannel`, `TeamsChat`. |
| Container ID | The container the context belongs to, e.g. a Teams team or a SharePoint container. |

## AI system plugins

Where the audit payload reports them, the plugins and connectors that grounded an answer are recorded (`copilot_ai_system_plugins`, linked per interaction by `copilot_event_ai_system_plugins`). Each plugin is identified by its ID, name and version; a version change is stored as a new row rather than rewriting the existing one, so history stays accurate.

## Credit Estimation

For interactions involving a Copilot agent (standard or custom), the engine estimates the number of **Copilot Credits** consumed based on the Microsoft Copilot Studio billing model.

| Billing Category | Credits | How Detected |
|-|-|-|
| Generative answer | 2 per response | Response messages that are not prompts. |
| Tenant Graph grounding | 10 per grounded answer | Accessed resources from SharePoint, OneDrive, Email, or Teams. |
| Agent action (e.g. deep reasoning) | 5 per action | `DEEP_LEO` model detected in `ModelTransparencyDetails`. |

The credit estimate is stored both as a total and as a JSON breakdown per event.

Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management>

## App Hosts

The `AppHost` value indicates which Copilot surface the user was interacting with. Known values include:

Assist365, Bing, BashTool, DevUI, Excel, Loop, M365AdminCenter, M365App, Office, OneNote, Outlook, Planner, PowerPoint, SharePoint, Stream, Teams, VivaCopilot, VivaEngage, VivaGoals, Whiteboard, Word.

## Custom Agent Detection

If the `AgentName` and `AgentId` fields are not set in the audit event but `AppIdentity` contains an organisation ID, the engine extracts the agent name from the `AppIdentity` string (format: `Copilot.Studio.Default-{OrgId}-{AgentName}`). These are flagged as custom agents via the `is_custom_agent` column.

## Fuller audit-field capture

*Expanded in Stable build 1807.*

The importer previously downloaded and parsed the full Copilot audit record but stored only part of it. It now keeps the rest as well. **No new API call, permission or import-cycle cost** — this is data that was already being fetched and then discarded:

| Now stored | Previously |
|-|-|
| Every interaction context | Only the first file context and the first meeting context |
| Accessed-resource `Action` and `listItemUniqueId` | Dropped |
| AI system plugins that grounded the answer | Dropped |
| Prompt messages, and message sizes | Response message IDs only |
| AI model provider and version | Model name only |
| Thread ID, client region, Copilot log version | Dropped |

> **There is no backfill.** Office 365 Management Activity API content is only retrievable for about **7 days**, so these fields are populated for **newly imported interactions only**. Interactions imported before you upgrade keep `NULL` values and no child rows, and there is no way to recover them. The longer you leave the upgrade, the larger the gap in the middle of your history.

Two consequences worth planning for:

- **`copilot_event_messages` roughly doubles in row count**, because prompt rows are now imported alongside response rows (payloads typically carry one of each). Message *text* is still never stored.
- **`copilot_event_accessed_resources` can gain rows for interactions it already covered**, because a resource that was both read and written in one interaction is now two rows rather than one collapsed row.

## Copilot usage reports

*Added in Stable build 1807. Config flag: `GraphCopilotUsageReports`. Off by default.*

Separate from everything above. The audit-feed import describes **interactions we observed**; this one pulls **Microsoft's own official Copilot usage reporting** from Graph — the same figures the Microsoft 365 admin centre shows, which is what customers will compare our numbers against.

Three reports are imported into three tables:

| Report | Table |
|-|-|
| Copilot user-count summary | `copilot_user_count_log` |
| Copilot user-count trend | `copilot_user_count_log` |
| Per-user Copilot usage detail | `copilot_usage_user_activity_log` |

Plus `copilot_usage_report_import_log`, one row per import run, so the Health page can show whether the last run succeeded.

- **Permission:** `Reports.Read.All`, admin-consented.
- **Global cloud only.** Outside the global cloud these endpoints return 404, which the importer tolerates and records as the reason.
- **A missing or unconsented grant now fails the import.** Previously a 403 was swallowed and recorded as an empty day, which read as "this tenant has no Copilot licences" and suppressed retry for 24 hours. It now surfaces the HTTP status on the Health page instead. A genuinely empty report is still a clean success.
- **Retention:** these tables had no age bound before Stable build 1807 and grew forever. `Clean Old Data Data.sql` now purges them in 10,000-row batches. That script is **not** deployed by the installer — see [Updating the solution](Updating%20the%20solution).

## Copilot AI interaction history (prompt history)

*Added in Stable build 1807. Config flag: `CopilotInteractionHistory`. Off by default, and deliberately harder to enable than the others.*

Imports Copilot prompt history from `/copilot/users/{id}/interactionHistory/getAllEnterpriseInteractions`.

### What is stored — and what is not

**Never stored:** prompt text, response text.

**Stored:** derived statistics per interaction — body character and word counts, attachment / link / mention / context counts, response latency, app class, conversation type, locale, device.

**Additionally stored when [Cognitive Services](Configuration%20Reference#cognitive-services-optional) is configured:** a detected language, a positive-sentiment confidence score (0.0–1.0), and extracted keywords.

> **This is a new egress path for prompt content.** Enabling cognitive enrichment sends prompt text to Azure AI Language for analysis. The extracted keywords that come back are stored, and a keyword can amount to a whole short prompt. Decide this deliberately — see [Security Model → Copilot prompt content](Security%20Model#copilot-prompt-content).

### Three prerequisites, all required

1. **`AiEnterpriseInteraction.Read.All`** — application permission, **not requested or granted by the installer**. An Entra administrator must add it to the runtime app registration and grant admin consent explicitly.
2. **The `M365_COPILOT_BUSINESS_CHAT` service plan** on each user. Users without it return nothing.
3. **A scope.** The endpoint is **one HTTP call per user**. At the ~200,000-user design target an unscoped run means 200,000 Graph calls per cycle — point it at a pilot group with `UserGroupsFilter`. `UserGroupsFilter` is an optional narrowing rather than a precondition, so leaving it unset runs **tenant-wide**. The import is also capped per cycle as a backstop, and resumes where it left off.

### What it powers

The Copilot tab in Reports gains three visuals when Cognitive Services is configured: a keyword word cloud, weekly prompt sentiment, and a prompt-language breakdown. Without it the three are hidden and the page explains why.

### Tables

`copilot_interactions`, `copilot_interaction_sessions`, `copilot_interaction_keywords`, `copilot_interaction_user_watermarks`, plus lookups (`copilot_interaction_types`, `copilot_interaction_app_classes`, `copilot_interaction_conversation_types`, `copilot_interaction_locales`, `copilot_interaction_devices`) and `copilot_interaction_import_log`.

`copilot_interaction_user_watermarks` records how far the import got per user and is deliberately **not** cleaned by the retention job — deleting it would make the next run re-scan every user's whole backfill window.

## Database Tables

All Copilot data is stored in the tables documented in the [Database Schema](Database%20Schema#copilot) page. The key tables are:

| Table | Purpose |
|-|-|
| `copilot_chats` | Core interaction record: app host, agent, credit estimate, thread ID, client region, log version. Links to `audit_events`. |
| `copilot_event_files` | File context: name, extension, URL, site. First file context only. |
| `copilot_event_meetings` | Meeting context: links to `online_meetings`. First meeting context only. |
| `copilot_event_contexts` | **Every** context on the interaction, unresolved and verbatim. |
| `copilot_event_context_types` | Lookup for context types (`docx`, `TeamsMeeting`, …). |
| `copilot_agents` | Agent definitions: name, agent ID, custom flag. |
| `copilot_event_accessed_resources` | Resources Copilot referenced, with type, action, list item ID, sensitivity label and the cross-prompt injection (XPIA) flag. |
| `copilot_event_accessed_resource_actions` | Lookup for the action performed against a resource (`Read`, …). |
| `copilot_event_messages` | Prompt and response messages: ID, size, which of the two it is, and the jailbreak flag. No message text. |
| `copilot_ai_models` / `copilot_event_ai_models` | AI models used per interaction, with provider and version. |
| `copilot_ai_system_plugins` / `copilot_event_ai_system_plugins` | Plugins/connectors that grounded each answer. |
| `sensitivity_labels` | Shared sensitivity label lookup. |

## DLP impact on Copilot

Microsoft Purview DLP policies can stop Copilot using content. The **DLP impact** report (Insights → DLP impact) shows which **agents** and which **people** were affected, how often, and by which policies — agent and person rows expand to reveal the individual policies behind their numbers.

> **This needs no extra permission and no extra import toggle.** It works with the `Copilot` import you already have on.

That is not an accident of design, it is how Microsoft publishes the data. DLP policies scoped to the **"Microsoft 365 Copilot and Copilot Chat"** location do **not** emit records on the separate `DLP.All` audit feed — Microsoft documents that feed's workloads as Exchange Online, Endpoint and SharePoint/OneDrive only. A Copilot block is reported *inside* the `CopilotInteraction` record instead, on `AccessedResources[].Status` and `AccessedResources[].PolicyDetails`, alongside `AgentId` / `AgentName`. Those records are therefore the **only** source that can attribute a DLP block to a specific agent. See [Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot).

### Blocked vs audited-only — read this before acting on the numbers

Every figure is split into two columns, and the difference matters:

| Column | Meaning |
|-|-|
| **Blocked** | The user did **not** get the content. |
| **Audited only** | A policy matched but withheld nothing — typically a rule still in **simulation** (`RuleMode = "Audit only"`), or one whose actions are notify/report only. |

A rule can list `BlockAccess` and still block nothing because it is running in simulation, so the two are never merged. The classification is deliberately conservative in both directions: an access failure carrying **no** policy detail is treated as *not DLP at all* (it is usually a deleted file or a permissions problem), and an action we don't recognise is treated as non-blocking rather than inventing a block.

### Copilot governance signals

Below the DLP tables, the page shows the prompt-safety and grounding signals Microsoft records on every Copilot interaction, for the same period and narrowed by any filter an administrator has applied to your reports, like the rest of the page. Like the DLP figures, it needs **no extra permission, toggle or schema change**: every value comes from the Copilot audit records the `Copilot` import already stores. Everything shown is an aggregate, so it needs no portal role beyond signing in.

| Figure | What it means | Stored in |
|-|-|-|
| **Jailbreak attempts** | Interactions with a prompt Microsoft flagged as an attempt to get round Copilot's safeguards, **per 10,000** of the interactions on which the flag was reported. | `copilot_event_messages.jailbreak_detected` (`Messages[].JailbreakDetected`) |
| **Cross-prompt injection (XPIA)** | Interactions in which Microsoft detected instructions planted in a resource Copilot used, **per 10,000** of the interactions on which the flag was reported. | `copilot_event_accessed_resources.xpia_detected` (`AccessedResources[].XPIADetected`) |
| **Labelled content used** | The share of the resources Copilot used that carried a sensitivity label. A resource counts once for **each interaction** that used it, so this measures how often Copilot works with labelled content, not how much labelled content exists. | `copilot_event_accessed_resources.sensitivity_label_id` |
| **AI models** | Interactions per model name, as a share of **all** interactions in the period. `DEEP_LEO` is the model Microsoft reports when Copilot used deep reasoning. | `copilot_ai_models` / `copilot_event_ai_models` |
| **System plugins** | Interactions per plugin, as a share of all interactions. `BingWebSearch` means Copilot searched the public web. | `copilot_ai_system_plugins` / `copilot_event_ai_system_plugins` |
| **Agents with DLP blocks** | The distinct agents a DLP policy blocked in the period, and the five blocked most. Whether each one is still worth keeping is its **Retire** / **Review** verdict on **Copilot Adoption → Agents**, which the card links to rather than repeating. | `copilot_dlp_events` (the same data as the tables above) |

Model and plugin names are shown exactly as Microsoft reports them, in every portal language.

#### "Not reported" is not "clean"

Each rate is shown with its numerator **and** its denominator, plus how many of the period's interactions reported the flag at all — for example *"3 of the 12,000 interactions where Microsoft reported the signal"* and *"Reported on 12,000 of 20,000 interactions in this period (60%)"*. An interaction whose flag is missing is counted in **neither** figure: a missing flag means Microsoft did not report it, not that nothing happened, and counting it as clean would dilute the rate with interactions nobody checked. When no interaction in the period reported a flag, the card says **Not reported** instead of showing a rate, never *0 per 10,000*.

Expect the reported count to be well below the number of interactions when the period reaches back before your upgrade to **Stable build 1832**, the first build that stored the two flags. Older interactions keep `NULL` (there is no backfill; the values do survive in `audit_events.event_data` if you ever need them), so they fall out of both sides of the rate rather than pulling it towards zero.

The model shares do not add up to 100%: Microsoft does not name the model for most Microsoft 365 Copilot interactions ([Audit logs for Copilot and AI applications](https://learn.microsoft.com/en-us/purview/audit-copilot), `ModelTransparencyDetails`), and one interaction can use several models or plugins.

#### Cost on a large tenant

No index carries the jailbreak or XPIA flag, so each load scans `copilot_event_messages` and `copilot_event_accessed_resources` and joins them to the period's interactions. Measured on a synthetic tenant of 200,000 users (4 million interactions over 180 days, 8.4 million messages, 7 million accessed resources) on SQL Server Express LocalDB, which runs every query on a single core, the whole section took about **6 seconds for a 28-day period and about 11 seconds for 90 days**. Editions that run queries in parallel, such as Azure SQL Database, may be faster; either way, plan for seconds rather than milliseconds. The cost grows with how much Copilot history the database keeps, not only with the period, so it is highest on tenants that never prune it.

To keep that off the rest of the page:

- The section is loaded **by its own request**: the DLP figures appear without waiting for it, and if it fails it shows its own error while the rest of the page carries on.
- Its result is **cached in the web app for 10 minutes** per period and per filter, so a reload, or a second administrator opening the page, costs nothing.

For the same reason these figures are **not** in the Copilot Adoption workbook's *Snapshot facts* sheet: that analysis runs on every Copilot Adoption load and has to stay quick.

#### DLP evaluations Microsoft deferred

When Purview cannot finish a DLP evaluation in time it marks the interaction as deferred (`DLPEvaluationDeferred`). That interaction's DLP outcome is **unknown** — neither blocked nor allowed — so it is not counted in either column. The portal does not show deferred evaluations and nothing about them is stored. The Office 365 importer counts them as it imports and logs the total with each batch it commits, for example:

```text
DLP commit: 12 Copilot policy match(es) of which 4 blocked, 0 DLP.All rule match(es), 3 interaction(s) with a deferred (unknown) DLP evaluation.
```

A non-zero count that keeps appearing means the DLP figures for those periods are an undercount. Search the importer's WebJob log, or its Application Insights traces, for `deferred (unknown) DLP evaluation`.

### The optional tenant-wide half

The page's second section shows tenant-wide DLP activity (Exchange, SharePoint/OneDrive, endpoint devices) from the `DLP.All` feed. That part **is** optional and needs `ImportDlp` plus the separate `ActivityFeed.ReadDlp` consent — see [Prerequisites → Data Loss Prevention import is optional](Prerequisites#data-loss-prevention-import-is-optional-and-is-not-what-powers-copilot-dlp-reporting).

It is shown in its own section, and is deliberately **never** combined with the Copilot figures: those records carry the literal `UserKey = "DlpAgent"` and no agent identity at all, so joining them to Copilot activity would imply an attribution the audit data cannot support.

### Tables

| Table | Purpose |
|-|-|
| `copilot_dlp_events` | One row per (blocked or audited resource × policy × rule) on a Copilot interaction. Links to `copilot_chats`, so the agent and user come with it. |
| `dlp_rule_matches` | Tenant-wide rule matches from the `DLP.All` feed. Links to `audit_events`. No agent identity. |
| `dlp_policies` / `dlp_rules` / `dlp_actions` | Shared policy, rule (with severity and rule mode) and action lookups, used by both sources. |

> **Privacy:** the solution records that a policy fired — policy, rule, severity, action and the affected resource's name and sensitivity label — and never the content that triggered it. It deliberately does not request the separate *"Read DLP policy events including sensitive details"* permission.

## Required Permissions

Copilot audit events are delivered through the Office 365 Management Activity API. The runtime application registration requires:

- **Office 365 Management APIs** – `ActivityFeed.Read` (application permission).
- **Microsoft Graph** – `OnlineMeetings.Read.All` and `Sites.Read.All` (application permissions) for resolving meeting and file metadata.

The two Graph-based Copilot imports need their own permissions on top:

- **`Reports.Read.All`** — for [Copilot usage reports](#copilot-usage-reports).
- **`AiEnterpriseInteraction.Read.All`** — for [Copilot AI interaction history](#copilot-ai-interaction-history-prompt-history). **Not granted by the installer**; needs explicit admin consent.

Nothing extra is needed for [DLP impact on Copilot](#dlp-impact-on-copilot) — it reads the Copilot audit records above. `ActivityFeed.ReadDlp` is only for the **optional** tenant-wide DLP section.

### Meeting enrichment also needs a Teams application access policy

`OnlineMeetings.Read.All` on its own is **not enough** to read meeting details. Microsoft Graph additionally requires the tenant to grant the runtime application an **application access policy** for the users whose meetings should be readable. Without it, every meeting lookup is refused with:

```
403 Forbidden - No application access policy found for this app <app-id> on the user
```

This is a **tenant configuration step**, not a product fault. When it's missing, Copilot events still import normally — only the meeting name / meeting created date are blank, and the importer logs a single warning per import run explaining the fix.

To grant it, a Teams administrator runs (in the [Microsoft Teams PowerShell module](https://learn.microsoft.com/microsoftteams/teams-powershell-install)):

```powershell
Connect-MicrosoftTeams

# Create a policy that allows the runtime app to read online meetings
New-CsApplicationAccessPolicy -Identity M365AnalyticsMeetingRead `
    -AppIds "<runtime-app-client-id>" `
    -Description "Microsoft 365 Analytics Insights - Copilot meeting enrichment"

# Grant it tenant-wide...
Grant-CsApplicationAccessPolicy -PolicyName M365AnalyticsMeetingRead -Global

# ...or to specific users only
Grant-CsApplicationAccessPolicy -PolicyName M365AnalyticsMeetingRead -Identity user@contoso.com
```

Policy changes can take a few hours to take effect. See [Configure application access policy](https://learn.microsoft.com/graph/cloud-communication-online-meeting-application-access-policy) for the full reference.
