Microsoft 365 Copilot is the area this solution goes deepest on. Start here for anything Copilot: what you can find out and where, how the cost and value figures relate, and the reference for the Copilot data itself — what is collected, when it arrives and which permissions it needs.

New to the solution? Read [Getting started](Getting%20Started) and [How it works](How%20It%20Works) first.

## What you can find out

| Question | Where to look | What it needs |
|-|-|-|
| Who should keep a Copilot licence, and who should get one? How engaged are licensed people, and is use becoming a habit? | The **Copilot Adoption** page: [user guide](Copilot%20Adoption%20User%20Guide) and [specification](Copilot%20Adoption%20Tool) | Copilot interactions and user metadata; Microsoft 365 usage reports to find people who would benefit from a licence. See [minimum permissions](Copilot%20Adoption%20permissions) |
| How does our organisation compare with the patterns in Microsoft's Work Trend Index? | [Work Trend Index](Work%20Trend%20Index) | As for Copilot Adoption |
| How much is Copilot used, in which apps, and how are prompts trending? | The **Copilot usage** and **Prompt insights** reports under **Insights → Copilot**: [Copilot reports and prompt history](Copilot%20Reports%20and%20Prompt%20History) | Copilot interactions; optionally Microsoft's usage reports and prompt statistics |
| Which agents do people use, who made them, and what kind are they? | The Copilot Adoption **Agents** tab, and the **Copilot agents** report under **Insights → Agents**: [Copilot agent evidence](Copilot%20Agent%20Evidence) | Copilot interactions |
| What do people use Copilot for? | [Prompt categories](Prompt%20Categories) (optional) | Prompt statistics, an Azure OpenAI deployment and an explicit opt-in |
| Is data loss prevention blocking Copilot? How often are jailbreak attempts detected? | The **DLP impact** page: [DLP and governance](Copilot%20DLP%20and%20Governance) | Copilot interactions; nothing extra |
| What do our Copilot Studio agents cost? | The **Agent costs** page: [Agent costs](Agent%20Costs) | The Copilot Studio credits and Azure costs imports |
| What does Copilot cost here, and what does the evidence of use support? | The **Copilot investment** page (*Unreleased*, [PR #787](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/787)): [Copilot investment](Copilot%20Investment) | Copilot interactions and user metadata, plus [investment assumptions](Copilot%20Investment%20Assumptions) saved by an administrator; billed Studio credits and credit readings where those imports are on |
| Who consumed Copilot credits, when, and from which source? | The **Copilot spend** page (*Unreleased*, [PR #787](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/787)): [Copilot spend](Copilot%20Spend) | The Copilot Studio credits import and/or the Copilot credit history preview |
| How many Copilot credits has each person used this month? | [Copilot credit history](Experimental%20Copilot%20Credit%20Connection) (preview) | A delegated Microsoft Graph connection |
| Which agent packages are available in our tenant? | [Agent 365 package catalog](Agent%20365%20Package%20Catalog) | `CopilotPackages.Read.All` and a Microsoft Agent 365 licence |
| What happened before we installed? | [Copilot audit backfill](Copilot%20Backfill) (Preview) | `AuditLogsQuery.Read.All` |

## Good to know about cost and value figures

The solution reports cost and value from separate sources that answer different questions. Never add them together:

- **Estimated Copilot Credits** come from the audit log. They are an estimate, [worked out from each interaction](Copilot%20Agent%20Evidence#credit-estimation), **not a bill**.
- **Billed Copilot Studio credits** and **Azure spend** need the optional [agent cost imports](Agent%20Costs). That is what Microsoft actually charged.
- **Copilot credit history** (preview) holds Microsoft's month-to-date readings per person. Readings on different days overlap, so they [can't be summed](Experimental%20Copilot%20Credit%20Connection#are-these-todays-costs-or-month-to-date-consumption).
- **Time saved** on the Copilot Adoption page is **modelled hours**, never currency or measured productivity. See [Time saved](Copilot%20Adoption%20Time%20Saved%20Reference).
- **Copilot investment** (*Unreleased*, [PR #787](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/787)) models money from your organisation's own [saved assumptions](Copilot%20Investment%20Assumptions). It is never an invoice or a measured saving.

How far back you can look depends on your own retention: the database keeps whatever you have imported until you remove it.

<a id="guide-topics"></a>
## The Copilot data in depth

The rest of this page is the reference for the Copilot data: [where it comes from](#data-source), [when it is imported](#import-schedule), [what is tracked](#what-is-tracked), [accessed resources](#accessed-resources), [interaction contexts](#interaction-contexts), [AI system plugins](#ai-system-plugins) and [required permissions](#required-permissions). These pages go further:

| Page | Covers |
|-|-|
| [Copilot agent evidence](Copilot%20Agent%20Evidence) | Credit estimation, app hosts, what kind of agent each is and who made it, and how a Copilot Studio agent's turns are counted |
| [Copilot reports and prompt history](Copilot%20Reports%20and%20Prompt%20History) | Microsoft's [Copilot usage reports](Copilot%20Reports%20and%20Prompt%20History#copilot-usage-reports), the optional [AI interaction history](Copilot%20Reports%20and%20Prompt%20History#copilot-ai-interaction-history-prompt-history) (prompt statistics, never the text) and the [database tables](Copilot%20Reports%20and%20Prompt%20History#database-tables) |
| [Copilot DLP and governance](Copilot%20DLP%20and%20Governance) | [DLP impact on Copilot](Copilot%20DLP%20and%20Governance#dlp-impact-on-copilot) and the [governance signals](Copilot%20DLP%20and%20Governance#copilot-governance-signals): jailbreak and XPIA rates, labelled content, models and plugins |
| [Copilot and optional data collection](Copilot%20and%20Optional%20Data%20Collection) | What each optional feed collects (usage reports, interaction history, prompt categories, DLP, agent costs, Power Platform and sent email), and how file and meeting details are retried when a lookup fails |
| [Copilot audit backfill](Copilot%20Backfill) and [backfill recovery](Copilot%20Backfill%20Recovery) | Importing interactions older than the live import can reach (Preview), and recovering a backfill that stopped |
| [Copilot historical evidence repair](Copilot%20Historical%20Evidence%20Repair) | An optional, bounded repair of the agent, credit and turn evidence that older builds stored |
| [Database schema → Copilot](Database%20Copilot%20Schema#copilot) | Every Copilot table and column |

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

Builds before Stable 1856 stored a Teams meeting in `online_meetings` again with every import batch that mentioned it, so one meeting could have many rows. From 1856 ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)) the importer looks a meeting up by its ID, and migration `202610221500003_UniqueOnlineMeetingIds` removes the copies already stored, keeping one row per meeting and moving its links onto it. See [Upgrade to Build 1856 → Migration 003](Upgrade%20to%20the%20Next%20Release#migration-003-duplicate-teams-meeting-rows-are-removed).

Every context is additionally recorded verbatim in `copilot_event_contexts`, so nothing is lost when an interaction has several:

| Field | Description |
|-|-|
| Context reference | The context identifier — typically a document URL or a Teams thread ID. |
| Context type | e.g. `docx`, `TeamsMeeting`, `TeamsChannel`, `TeamsChat`. |
| Container ID | The container the context belongs to, e.g. a Teams team or a SharePoint container. |

## AI system plugins

Where the audit payload reports them, the plugins and connectors that grounded an answer are recorded (`copilot_ai_system_plugins`, linked per interaction by `copilot_event_ai_system_plugins`). Each plugin is identified by its ID, name and version; a version change is stored as a new row rather than rewriting the existing one, so history stays accurate.

## Required Permissions

All of these are **application** permissions on the runtime app registration. The installer grants none of them: an administrator adds each one and grants admin consent.

| Permission | API | Needed for |
|-|-|-|
| `ActivityFeed.Read` | Office 365 Management APIs | **Required.** Copilot interactions, read from the audit log |
| `User.Read.All` and `Organization.Read.All` | Microsoft Graph | **Required for Copilot Adoption.** People and their licences, and the licences you have bought (the user metadata import). See [minimum permissions for Copilot Adoption](Copilot%20Adoption%20permissions) |
| `Sites.Read.All` | Microsoft Graph | Optional. The names and URLs of the files Copilot used |
| `OnlineMeetings.Read.All` | Microsoft Graph | Optional. Meeting names and dates. Also needs a [Teams application access policy](#meeting-enrichment-also-needs-a-teams-application-access-policy) |
| `Reports.Read.All` | Microsoft Graph | Optional. [Copilot usage reports](Copilot%20Reports%20and%20Prompt%20History#copilot-usage-reports) and the Microsoft 365 usage reports |
| `AiEnterpriseInteraction.Read.All` | Microsoft Graph | Optional. [Copilot AI interaction history](Copilot%20Reports%20and%20Prompt%20History#copilot-ai-interaction-history-prompt-history) (prompt statistics) |
| `AuditLogsQuery.Read.All` | Microsoft Graph | Optional. The [Copilot audit backfill](Copilot%20Backfill#backfilling-older-copilot-history-preview) (Preview). It can read your whole unified audit log, so consider removing it once you no longer need the backfill |
| `ActivityFeed.ReadDlp` | Office 365 Management APIs | Optional. Only the tenant-wide DLP section; DLP impact on Copilot needs nothing extra |

Admin consent for a Microsoft Graph application permission needs a Privileged Role Administrator or Global Administrator.

<a id="three-prerequisites-all-required"></a>
**Prompt statistics have three prerequisites, all required:** `AiEnterpriseInteraction.Read.All` with admin consent, the `M365_COPILOT_BUSINESS_CHAT` service plan on each person, and in practice a scope, because the import makes one Graph call per person. See [Three prerequisites, all required](Copilot%20Reports%20and%20Prompt%20History#three-prerequisites-all-required).

<a id="the-optional-tenant-wide-half"></a>
**DLP:** [DLP impact on Copilot](Copilot%20DLP%20and%20Governance#dlp-impact-on-copilot) reads the Copilot audit records and needs nothing extra. Only the optional tenant-wide section (Exchange, SharePoint, OneDrive and endpoint DLP activity) needs the `ImportDlp` import and `ActivityFeed.ReadDlp`. See [The optional tenant-wide half](Copilot%20DLP%20and%20Governance#the-optional-tenant-wide-half).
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
