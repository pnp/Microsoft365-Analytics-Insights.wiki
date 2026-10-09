# What data is collected

This solution can store analytics data for the following metrics for Microsoft 365, if fully enabled. For the data-collection architecture and Azure costs, see [Architecture & costs](Architecture%20and%20Costs).

> **Note**: depending on your requirements, not all areas of the solution need to be fully enabled. For all the data to be recorded for each area various permissions are needed, but if only a specific subset of statistics is required, the solution can work on a subset of permissions where appropriate. See [Prerequisites → Permissions](Prerequisites#permissions).

> **Collecting data about some people only**: set `UserGroupsFilter` to limit every import below to the members of named Entra groups. See [Configuration Reference → Restricting imports to Entra groups](Configuration%20Reference#restricting-imports-to-entra-groups-usergroupsfilter) for exactly what each import does under a filter.

## SharePoint Online (Web and Audit Log)

Usage focused on web-traffic & file usage activity.

| Element | Description |
|-|-|
| Web-browsing: page hits, clicks & user sessions | Browser sessions (start & end browsing).<br/>Hits in each session with time on page.<br/>Performance data – server-side & client-side rendering times.<br/>User location information: country, province, city.<br/>Browser & device used.<br/>Hit associated site-collection & web.<br/>Links clicked on in each page of a session. Link text, CSS class names, and URL. |
| File activity | File events: view, edit, delete etc, for any files in the configured sites. |
| Searches | Searches made from the SharePoint Online website.|
| Pages metadata | All page properties & metadata associated with visited pages; list properties & taxonomies. |
| Page comments and likes | For SharePoint pages with comments and likes (for the page), they are read by the JavaScript tracker and stored in the SQL database. Comments are stored too with a sentiment score & detected language if a text analytics service is configured. |

> Link clicks tracked where possible. Some links suppress click events so cannot be seen by our tracking code.

## SharePoint Usage

| Element | Description |
|-|-|
| SharePoint user activity, daily. More information on fields in activity reports: [https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide\#which-activity-reports-are-available-in-the-admin-center](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide#which-activity-reports-are-available-in-the-admin-center) | By user: Files viewed or edited. Files synced. Files shared internally. Files shared externally. |
| SharePoint site activity, weekly | By site per week: External Sharing count File Count Active File Count Page View Count Visited Page Count Anonymous Link Count Company Link Count Secure Link for Guest Count Secure Link for Member Count Storage Used (Byte) Storage Allocated (Byte) |

## Teams & Calls

Statistics focused on adoption. All information is historical, and a snapshot kept each day the solution is running.

| Element | Description |
|-|-|
| Teams | Owners & membership. Channels (see below). Add-ins & tabs deployed. |
| Channels in Teams | Tabs deployed. Chat count. Sentiment score of chats. Chat keywords. Chat languages. |
| Teams user activity. More information on fields: <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-teams-user-activity-preview?view=o365-worldwide> | By user: Private chat count. Team chat count. Calls count. Meetings count. Ad-hoc meetings attended count. Ad-hoc meetings organized count. Meetings attended count. Meetings organized count. Scheduled one-time meetings attended count. Scheduled one-time meetings organized count. Scheduled recurring meetings attended count. Scheduled recurring meetings organized count. Audio duration seconds. Video duration seconds. Screenshare duration seconds. |
| Teams’ user device activity | If each user has used: Web interface. iOS. Android. Windows Phone. Mac. Windows. |
| Calls & meetings | Call start & end. Type (group/peer2peer). Call organizer. "Sessions" (each connected person is a separate session) Start & end. Attendee. Modalities (audio/video/screenshare). Quality feedback given (if any): Star-rating. Comments. Failures detected (if any): Reason. Stage. |

## Outlook Usage

High-level Outlook usage statistics.

| Element | Description |
|-|-|
| User activity. More information on fields in activity reports: [https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide\#which-activity-reports-are-available-in-the-admin-center](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide#which-activity-reports-are-available-in-the-admin-center) | By user: Email send count. Email receive count. Email read count. Meeting created count. Meeting interacted count. |
| Sent emails (optional). Read directly from each user's `sentitems` folder via the Graph delta query. Requires the `Mail.Read` Graph application permission. | Per recipient of each sent message: subject, sent date/time, sender address, recipient address, and (optional) Azure AI Language positive-sentiment score for the message body. |

## OneDrive Usage

Statistics focused on adoption. All information is historical, and a snapshot kept each day the solution is running.

| Element | Description |
|-|-|
| User activity. More information on fields in activity reports: [https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide\#which-activity-reports-are-available-in-the-admin-center](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide#which-activity-reports-are-available-in-the-admin-center) | By user: Files viewed or edited. Files synced. Files shared internally. Files shared externally. Storage used in bytes. Active file count. Total file count. |

## Viva Engage (Yammer) Usage

Statistics focused on groups & user activity. All information is historical, and a snapshot kept each day the solution is running.

| Element | Description |
|-|-|
| Yammer activity. More information on fields in activity reports: [https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide\#which-activity-reports-are-available-in-the-admin-center](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide#which-activity-reports-are-available-in-the-admin-center) | By user: Posted count. Read count. Liked count. By group: Posted count. Read count. Liked count. Member count. |

> **The legacy Viva Engage *message* import has been retired.** It had not been written to for years, and its tables (`yammer_messages`, `yammer_msg_to_stream`) were removed by the `RetireUnusedAuditYammerStreamTables` migration. Per-message detail — total/likes/replies/followers counts and the Stream-embed relation — is therefore **no longer collected**. The Viva Engage **usage reports** above are a different import and are unaffected.

## User Apps and Platforms Usage

Statistics that provides the details about which apps and platforms users have used, each day the solution is running.

| Element | Description |
|-|-|
| Microsoft 365 apps usage <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft365-apps-usage-ww?view=o365-worldwide> | By user: Apps (Outlook, Word, Excel, PowerPoint, OneNote, and Teams) Platforms (Windows, Mac, Web, and Mobile) |

## Microsoft Agent 365 package catalog

**Upcoming release; default off.** `Agent365PackageCatalog=True` imports documented catalog/aggregate metrics. It needs an Agent 365 licence and application-consented `CopilotPackages.Read.All`. Catalog metadata is not per-user activity, billed credits or a verified agent-owner join. See [Agent 365 package catalog](Agent%20365%20Package%20Catalog).

### Per-user Teams apps tracking (removed)

**Removed in Stable build 1807.** The solution used to record which Teams apps each user had installed, one row per user per app per day, via `TeamsAppInstallation.ReadForUser.All` and the `GraphUserApps` flag.

It was removed because it grew faster than anything else in the schema for a report almost nobody used. What this means in practice:

- **The import is gone.** No new per-user app-install data is collected.
- **`detail?category=app-installs` in User Data Lookup returns HTTP 400.** Any script or integration calling it directly will start failing.
- **`GraphUserApps` is no longer a config setting.** Older saved configs still load — the flag is ignored.
- **`TeamsAppInstallation.ReadForUser.All` is no longer needed** and can be revoked.
- **Existing history is not deleted.** The three add-on tables are dropped only if all three are empty; if you hold data they are retained read-only, along with their reporting views — but reachable only via SQL and those views, not the API.

## Stream Activity (retired)

**Microsoft Stream (Classic) has been retired by Microsoft**, so no tenant produces these events any more. The dedicated Stream tables (`stream_videos`, `event_meta_stream`) and the Streams-to-Yammer post relation were removed by the `RetireUnusedAuditYammerStreamTables` migration.

Stream records that do still arrive are imported as **generic audit events** (`audit_events` plus `event_meta_general`, which keeps the raw record JSON), so no audit coverage is lost. Existing data is only dropped if the tables are empty — see [Database Schema → Retired tables](Database%20Schema#retired-tables-retireunusedaudityammerstreamtables).

## Misc Audit Data

Every audit workload is opt-in. When `ActivityLog=True` the importer subscribes to `Audit.SharePoint`; the workloads below then arrive on the same feed. Copilot, Power Platform and DLP are gated separately by their own flags — see [Configuration reference → What to import](Configuration%20Reference#what-to-import--importjobsettings).

| Element | Description |
|-|-|
| Exchange audit events | Operation (i.e., "New-Mailbox") User Timestamp |
| General audit events | Operation (i.e., "ViewReport"). User. Timestamp. |
| Azure AD events | Operation (i.e., "UserLoggedIn"). User. Timestamp. |

## User Information & Attributes

For all users seen by the system & active in Azure AD, this information is read and stored:

| Element | Description |
|-|-|
| Users | Email. UPN. Office location. Usage location. Company name. Department. Job title. Manager. Azure AD identifier. |
| User SKUs | Assigned SKU for each user. |
| Licence history | When each user held each licence type: one record per continuous period, opened when the assignment appears and closed when it goes. Every licence type, not only Copilot. From the next stable release after build 1846, starting at the first licence refresh after the upgrade. |
| Licence seat counts | Each licence type's consumed and prepaid (enabled, warning and suspended) seat counts, at every licence refresh. Needs `Organization.Read.All`, which the user import already uses to read the tenant's licences. |

Licence history is kept indefinitely. Copilot Adoption reads it to find who held a Copilot seat during a past date range ([user guide](Copilot%20Adoption%20User%20Guide#choosing-the-reporting-period)). See [Database schema → Licence history](Database%20Schema#licence-history).

The SQL database table schema is explained in [Database schema](Database%20Schema).

## Copilot Events

*Config flag: `Copilot`. **Off by default.** Enabling it subscribes the importer to the `Audit.General` feed; no Entra permission beyond the existing `ActivityFeed.Read` is needed.*

| Element | Description |
|-|-|
| Copilot audit records | Date, user, app host, agent and audit-derived credit estimate; a record is not necessarily a new conversation or unique turn. Upcoming turn-aware queries pair duplicate runtime records and exclude maker testing from agent adoption. See [turn counting](Copilot#how-a-copilot-studio-agents-turns-are-counted). |
| Files involved with copilot | File name, extension, URL, and site. |
| Meetings involved with copilot | Meeting name and ID. |
| Accessed resources | Resource ID, name, site URL, type, and sensitivity label. |
| AI models used | Model name (e.g. deep reasoning models). |
| Response messages | Message ID per copilot interaction. |

Stable build 1807 additionally persists several fields the importer previously parsed and discarded: every interaction context (not just the first file or meeting), AI system plugins, accessed-resource actions, prompt messages and message sizes, thread ID, client region, Copilot log version, and AI model provider/version. **Rows imported earlier are not filled in** — Management Activity API content is only retrievable for 7 days, so these are populated for newly imported interactions only and existing rows keep `NULL`. See [Copilot → Fuller audit-field capture](Copilot#fuller-audit-field-capture). The optional [Copilot audit backfill](Copilot#backfilling-older-copilot-history-preview) (Preview) doesn't change that: it imports Copilot interactions that are missing, from up to 180 days back, and skips those already in the database with their Copilot details, so it doesn't fill these fields in.

## Copilot usage reports (optional)

*Config flag: `GraphCopilotUsageReports`. Off by default. Needs `Reports.Read.All`. Global cloud only.*

Microsoft's own official Copilot usage figures — the same ones the Microsoft 365 admin centre shows — pulled from Graph rather than inferred from the audit feed. Three reports: a user-count summary, a user-count trend, and per-user usage detail.

| Element | Description |
|-|-|
| Copilot user counts | Enabled and active user counts per app and date. |
| Per-user Copilot usage detail | Per user and date: last activity date per Copilot app, and prompt counts per app on report version 2. |

## Copilot AI interaction history (optional)

*Config flag: `CopilotInteractionHistory`. Off by default. Needs `AiEnterpriseInteraction.Read.All` — **explicit admin consent, not granted by the installer**.*

Copilot prompt history. **Prompt and response text are never stored.**

| Element | Description |
|-|-|
| Interaction statistics | Per interaction: body character and word counts, attachment / link / mention / context counts, response latency, app class, conversation type, locale, device, timestamp. |
| Language, sentiment, keywords | **Only when Cognitive Services is configured.** A detected language, a positive-sentiment confidence (0.0–1.0), and extracted keywords. |

> **Privacy.** Optional Azure AI Language receives prompt text and stores derived keywords, which can contain a short prompt. Upcoming Foundry categorisation is a **separate durable opt-in** data flow; leaving Language unconfigured does not disable it. Review [prompt-content governance](Security%20Model#copilot-prompt-content) and scope/cap the history import.

### Optional prompt categories (upcoming)

Interaction-history **user prompts only** can be classified against an immutable administrator taxonomy. The model receives bounded/truncated text in capped batches; stored facts are category/version and optional **administrator-assigned** Directing/Supervising labels, not raw prompts or model rationale. These are not a Work Trend Index survey score or O*NET mapping, and accuracy is not established by mocked tests.

No audit text is used, and Copilot Studio conversations are excluded by the history API. Prior discarded, failed/capped prompts are not automatically retried or recategorised. Aggregate mix/trend reporting requires **ten distinct people per shown group**. See [Prompt categories](Prompt%20Categories) for processing/retention/cost caveats and immediate importer-pause controls.

## DLP impact on Copilot

*No extra permission and no extra toggle — this works with the `Copilot` import you already have on.*

Microsoft Purview DLP policies can stop Copilot using content. DLP policies scoped to the **"Microsoft 365 Copilot and Copilot Chat"** location do **not** emit records on the separate `DLP.All` audit feed; a Copilot block is reported *inside* the `CopilotInteraction` record instead. Those records are therefore the only source that can attribute a DLP block to a specific agent.

| Element | Description |
|-|-|
| Copilot DLP matches | Per (resource × policy × rule) on an interaction: policy, rule (with severity and rule mode), action, affected resource name/type, sensitivity label, and whether the user was actually **blocked** or the rule merely **audited**. Carries the agent and user, via `copilot_chats`. |
| Tenant-wide DLP rule matches *(optional — `ImportDlp` + `ActivityFeed.ReadDlp`)* | Exchange, SharePoint/OneDrive and endpoint rule matches from the `DLP.All` feed: policy, rule, action, blocked flag. **No agent identity** — these records carry the literal `UserKey = "DlpAgent"`, so they are never combined with the Copilot figures. |

> **Blocked is not the same as "a policy matched".** A rule can list `BlockAccess` and still block nothing because it is running in **simulation** (`RuleMode = "Audit only"`). The two are reported separately and never merged.
>
> **Privacy.** The solution records *that* a policy fired — policy, rule, severity, action, and the affected resource's name and sensitivity label — and never the content that triggered it. It deliberately does not request the separate *"Read DLP policy events including sensitive details"* permission.

## Agent costs (optional)

*Config flags: `CopilotStudioCredits` and `AzureCostManagement`. Both off by default, and each needs its own extra grant that the installer deliberately does not make for you.*

Two separate imports from two different Microsoft APIs. See [Agent costs](Agent%20Costs) for the full setup.

| Element | Description |
|-|-|
| Copilot Studio credits, per agent *(upcoming delegated connection)* | Derived from permitted per-user/resource consumption, grouped by agent/environment/day/billing slice. Current billing-feature/harness evidence is shown; the schema's model/tool/channel columns do not mean Microsoft supplied those values. |
| Copilot Studio credits, per person *(same delegated reads; See PII to view)* | Attributed credits and directory resolution where possible. Unresolved people remain counted. Stored person rows follow import scope; agent/billing reads remain tenant-wide. |
| Copilot Studio credit capacity *(app-only Reader)* | Entitled/consumed/allocated/available/pay-as-you-go/status snapshots. **Copilot Studio capacity**, not Cowork funding or rollout headroom. |
| Azure costs *(needs `Cost Management Reader` on each scope)* | Daily Azure spend for the scopes and meters you point it at: subscription, resource, resource group, service, meter category/sub-category/name, cost, currency, quantity, and whether the figure is still an estimate. |

> **Azure costs have no user attribution, and never can.** Azure bills by resource — no Azure billing report, including the full cost export, records who caused a charge.
>
> **Microsoft Cowork's usage has no API**, so it can't be imported here; Copilot Adoption counts Cowork interactions from the Copilot audit log instead. Its pay-as-you-go spend does reach Azure, under the same `Microsoft Copilot Studio` service as Copilot Studio and Work IQ API, so the Azure costs import includes it, and can show it on its own once you separate it. See [Agent costs → Microsoft Cowork](Agent%20Costs#microsoft-cowork).

## Power Platform Adoption Events

Adoption-signal events for the Power Platform stack, read from both the legacy `PowerApps`/`MicrosoftFlow` audit workloads and the unified `PowerPlatform` admin activity feed (`RecordType=256`). No additional permissions are required beyond `ActivityFeed.Read`.

> **Prerequisite — Power Platform auditing must be turned on.** Review [the checklist](Prerequisites#power-platform-auditing-must-be-turned-on): tenant Purview audit and the required environment/workload configuration. Power BI/Fabric uses the tenant Purview audit log; there is not a separate Power BI toggle to enable in this guide.

| Element | Description |
|-|-|
| Power Apps launches | App ID, app name, environment, session ID, client type (Web/Mobile/Teams/etc.). |
| Power Apps shares | App, recipient user, role granted. |
| Power Automate flow runs | Flow ID, flow name, environment, run ID. |
| Power Automate flow shares | Flow, recipient user, role granted. |
| Power BI activity | Workspace, report (with report type), and dashboard for adoption-relevant events such as `ViewReport`. |
| Copilot Studio bot events | Bot ID, name, environment. |
| Connectors used by apps/flows | Connector name, publisher, premium flag, with junction tables linking apps and flows to the connectors they use. |

## Sent Email (optional)

A new opt-in importer reads each user's `sentitems` folder via Microsoft Graph. **Disabled by default**; enable by adding `SentEmails=True` to the `ImportJobSettings` app setting and granting the `Mail.Read` Graph application permission.

| Element | Description |
|-|-|
| Sent emails | Sender, subject, sent timestamp, Graph message ID. |
| Recipients | One row per (message, recipient address) in `sent_email_recipients`. |
| Sentiment score | Optional positive-sentiment score from Azure AI Language when Cognitive Services is enabled. |
