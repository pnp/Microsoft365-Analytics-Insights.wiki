## Guide topics

This entrypoint links to focused guides; detailed procedures, limitations and reference material are retained in the pages below.

- [Copilot Backfill](Copilot%20Backfill)
- [Copilot Backfill Recovery](Copilot%20Backfill%20Recovery)
- [Copilot Agent Evidence](Copilot%20Agent%20Evidence)
- [Copilot Historical Evidence Repair](Copilot%20Historical%20Evidence%20Repair)
- [Copilot Reports and Prompt History](Copilot%20Reports%20and%20Prompt%20History)
- [Copilot DLP and Governance](Copilot%20DLP%20and%20Governance)

---

Microsoft 365 Copilot is the area this solution goes deepest on. This page is the **reference for the Copilot data itself** — what is tracked, how it is collected, when it arrives, and which tables it lands in.

> **Release status:** agent Kind/Origin classification fixes, restored audit-derived credit estimates for newly processed records, one-turn pairing and the governance-signal section below shipped in **Stable build 1852**, published on **14 October 2026**. This does not include a whole-history repair of stored origins, estimates or turn pairs. Existing imports remain opt-in. Follow [Updating the solution](Updating%20the%20solution) for the required schema upgrade.

## The Copilot section

| Page | What it is for |
|-|-|
| **Copilot analytics** (this page) | What Copilot data the engine collects, the import schedule and how to backfill older history, credit estimation, prompt history, DLP impact and the database tables. |
| **[Copilot Adoption Tool](Copilot%20Adoption%20Tool)** | The specification for the Copilot Adoption area of the portal — what every figure means and the rules a new feature has to satisfy. |
| **[Copilot Adoption – User Guide](Copilot%20Adoption%20User%20Guide)** | The practical walkthrough: deciding who keeps a licence, who should get one, and where to spend enablement effort. |
| **[Agent costs](Agent%20Costs)** | Copilot Studio credits and Azure spend per agent — what Microsoft charges you, and for what. |
| **[Optional prompt categories](Prompt%20Categories)** | Explicit opt-in Foundry prompt categorisation: governance, customer taxonomies, cost caps, immutable versions and aggregate-only reporting (shipped in Stable 1852). |

Copilot data also shows up elsewhere: [what data is collected](Copilot%20and%20Optional%20Data%20Collection#copilot-events) lists the Copilot feeds alongside every other workload, and the [database schema](Database%20Copilot%20Schema#copilot) documents the tables in full.

### On this page

* [Data source](#data-source) and [import schedule](#import-schedule)
* [Backfilling older Copilot history](Copilot%20Backfill#backfilling-older-copilot-history-preview) (Preview) — importing interactions the live import could never reach
* [What is tracked](#what-is-tracked) — chat, file and meeting interactions
* [Accessed resources](#accessed-resources), [interaction contexts](#interaction-contexts) and [AI system plugins](#ai-system-plugins)
* [Credit estimation](Copilot%20Agent%20Evidence#credit-estimation), [app hosts](Copilot%20Agent%20Evidence#app-hosts) and [agent type](Copilot%20Agent%20Evidence#agent-type-who-made-it-and-what-kind-it-is) — who made an agent, and what `is_custom_agent` means
* [How a Copilot Studio agent's turns are counted](Copilot%20Agent%20Evidence#how-a-copilot-studio-agents-turns-are-counted) — one turn, one interaction, and maker testing
* [Copilot usage reports](Copilot%20Reports%20and%20Prompt%20History#copilot-usage-reports) — Microsoft's own official figures, from Graph
* [Copilot AI interaction history](Copilot%20Reports%20and%20Prompt%20History#copilot-ai-interaction-history-prompt-history) — prompt statistics, sentiment and keywords
* [DLP impact on Copilot](Copilot%20DLP%20and%20Governance#dlp-impact-on-copilot), including the [Copilot governance signals](Copilot%20DLP%20and%20Governance#copilot-governance-signals) — jailbreak and XPIA rates, labelled content, models and plugins
* [Database tables](Copilot%20Reports%20and%20Prompt%20History#database-tables) and [required permissions](#required-permissions)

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

The engine stores Copilot audit records and categorises each by its interaction context. A logical turn can produce more than one record; 1852's [turn-counting rules](Copilot%20Agent%20Evidence#how-a-copilot-studio-agents-turns-are-counted) prevent those extra records from inflating report counts.

### 1. Chat-Only Interactions

When a user interacts with Copilot without any file or meeting context (e.g. a general question in Teams chat or Bing).

| Field | Description |
|-|-|
| Date/time | When the interaction occurred (UTC). |
| User | The user who initiated the interaction. |
| App host | Which Copilot surface was used (e.g. Teams, Word, Excel, Outlook, Bing, M365App, etc). |
| Agent | The Copilot agent involved, if any, with what kind of agent it is and who made it (see [Agent type](Copilot%20Agent%20Evidence#agent-type-who-made-it-and-what-kind-it-is)). |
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

**Unreleased** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)): released builds stored a Teams meeting in `online_meetings` again with every import batch that mentioned it, so one meeting could have many rows. The fixed importer looks a meeting up by its ID, and migration `202610221500003_UniqueOnlineMeetingIds` removes the copies already stored, keeping one row per meeting and moving its links onto it. See [Updating the solution → Migration 003](Upgrade%20to%20the%20Next%20Release#migration-003-duplicate-teams-meeting-rows-are-removed).

Every context is additionally recorded verbatim in `copilot_event_contexts`, so nothing is lost when an interaction has several:

| Field | Description |
|-|-|
| Context reference | The context identifier — typically a document URL or a Teams thread ID. |
| Context type | e.g. `docx`, `TeamsMeeting`, `TeamsChannel`, `TeamsChat`. |
| Container ID | The container the context belongs to, e.g. a Teams team or a SharePoint container. |

## AI system plugins

Where the audit payload reports them, the plugins and connectors that grounded an answer are recorded (`copilot_ai_system_plugins`, linked per interaction by `copilot_event_ai_system_plugins`). Each plugin is identified by its ID, name and version; a version change is stored as a new row rather than rewriting the existing one, so history stays accurate.

## Required Permissions

Copilot audit events are delivered through the Office 365 Management Activity API. The runtime application registration requires:

- **Office 365 Management APIs** – `ActivityFeed.Read` (application permission).
- **Microsoft Graph** – `OnlineMeetings.Read.All` and `Sites.Read.All` (application permissions) for resolving meeting and file metadata.

The Graph-based Copilot features need their own permissions on top:

- **`Reports.Read.All`** — for [Copilot usage reports](Copilot%20Reports%20and%20Prompt%20History#copilot-usage-reports).
- **`AiEnterpriseInteraction.Read.All`** — for [Copilot AI interaction history](Copilot%20Reports%20and%20Prompt%20History#copilot-ai-interaction-history-prompt-history). **Not granted by the installer**; needs explicit admin consent.
- **`AuditLogsQuery.Read.All`** — only for the optional [Copilot audit backfill](Copilot%20Backfill#backfilling-older-copilot-history-preview) (Preview). Microsoft Graph application permission. **Not granted by the installer**; needs explicit admin consent, which for a Microsoft Graph application permission means a Privileged Role Administrator. It can read your whole unified audit log, so consider removing it once you no longer need the backfill.

Nothing extra is needed for [DLP impact on Copilot](Copilot%20DLP%20and%20Governance#dlp-impact-on-copilot) — it reads the Copilot audit records above. `ActivityFeed.ReadDlp` is only for the **optional** tenant-wide DLP section.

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
