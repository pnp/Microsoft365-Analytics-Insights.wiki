# Copilot Analytics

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

Copilot data also shows up elsewhere: [what data is collected](Data%20Collection#copilot-events) lists the Copilot feeds alongside every other workload, and the [database schema](Database%20Schema#copilot) documents the tables in full.

### On this page

* [Data source](#data-source) and [import schedule](#import-schedule)
* [Backfilling older Copilot history](#backfilling-older-copilot-history-preview) (Preview) — importing interactions the live import could never reach
* [What is tracked](#what-is-tracked) — chat, file and meeting interactions
* [Accessed resources](#accessed-resources), [interaction contexts](#interaction-contexts) and [AI system plugins](#ai-system-plugins)
* [Credit estimation](#credit-estimation), [app hosts](#app-hosts) and [agent type](#agent-type-who-made-it-and-what-kind-it-is) — who made an agent, and what `is_custom_agent` means
* [How a Copilot Studio agent's turns are counted](#how-a-copilot-studio-agents-turns-are-counted) — one turn, one interaction, and maker testing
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

## Backfilling older Copilot history (Preview)

The [live import](#import-schedule) does all the routine work: every importer cycle it fetches recent Copilot interactions, and nobody has to start it. The **Copilot audit backfill** is for one problem only: Copilot interactions from **more than about a week ago that were never imported**. The live import can never reach those, however long you wait. It reads the Office 365 Management Activity API, which only offers content up to about seven days old, and only content created after your tenant's subscription to the feed started. The interactions are still in the Microsoft 365 unified audit log, which keeps them for 180 days with standard auditing. The backfill searches that log through Microsoft Graph and imports what the live import missed.

> Not to be confused with *"Copilot interactions awaiting backfill"* on the Copilot Adoption page. That is an automatic upgrade of interactions already in the database, and needs nothing from you.

### Live import or backfill?

| | Live audit import | Copilot audit backfill (Preview) |
|---|---|---|
| **Use it for** | Keeping Copilot data up to date | Filling a gap in older history, once |
| **Runs** | Automatically, every importer cycle | Only when an administrator starts it. It then works a few minutes at a time, after the live import in each importer cycle, until it has searched every day |
| **Source** | Office 365 Management Activity API (`Audit.General`) | Microsoft Graph Audit Search (`/security/auditLog/queries`) over the unified audit log |
| **Reaches back** | The last `DaysBeforeNowToDownload` days (6 by default). The API only offers content up to about 7 days old | Up to 180 days before you start it, or from a later date you choose |
| **Imports** | Every workload you have switched on | Copilot interactions only (`CopilotInteraction`, record type 261) |
| **Permission** | `ActivityFeed.Read` (Office 365 Management APIs), one of the standard permissions | `AuditLogsQuery.Read.All` (Microsoft Graph, application). Optional, and **not** granted by the installer |

As a rule of thumb: if the missing history is less than about six days old, you don't need the backfill, because the live import catches up by itself once the importer is running again. If it's older than that, and less than 180 days old, use the backfill.

### When to use it, and when not

Use it after:

- **a new install**, to bring in Copilot history from before the install;
- **switching the `Copilot` import on**, to bring in history from before you did;
- **an importer outage of more than about a week**, for example after a client secret expired or a deployment broke.

Don't use it:

- **routinely, or on a schedule.** The live import keeps the data current.
- **to complete interactions already imported**, for example to fill in the [fields captured since build 1807](#fuller-audit-field-capture). It never changes a row that already exists.
- **for other workloads.** It imports Copilot interactions only.
- **for history older than 180 days.** It can't reach it, even if your tenant keeps audit records for longer.

### Before you start a backfill

1. **Grant `AuditLogsQuery.Read.All`.** On the runtime app registration, add the **Microsoft Graph** *application* permission `AuditLogsQuery.Read.All` and grant admin consent. Consenting to a Microsoft Graph application permission needs a **Privileged Role Administrator** (or Global Administrator). See [Backfill privacy](#backfill-privacy) for why you may want to remove it again afterwards.
2. **Give it an importer cycle.** The importer checks the permission on the token it uses for each cycle, so a backfill picked up by a cycle that began before the consent fails with a missing-permission error. Wait until **Service health → Import liveness** shows a cycle that finished after you granted consent. If a backfill does fail this way, just start a new one.
3. **Check that the `Copilot` import is on, and that the web app and web job have a `Storage` connection string.** The backfill keeps its progress in the `AnalyticsState` Azure table (partition `CopilotAuditBackfill`), where both can see it. If either is missing, the page says so and won't start a backfill.

### Starting, following and cancelling a backfill

Open **Administration → Copilot audit backfill** (`#/admin/copilot-audit-backfill`). It needs the **Administration** permission only, not See PII.

1. Optionally set **Earliest date**. It is a UTC date. Leave it empty to go back the full 180 days; an earlier date is moved forward to 180 days ago. There is no end date: a backfill always runs up to the moment you start it.
2. Select **Start backfill**. It shows **Queued** until the importer's next cycle picks it up, then **Running**.

Only one backfill runs at a time, and the page shows only the latest. While one is queued or running, the page refreshes itself every few seconds.

| Row | What it tells you |
|---|---|
| **Permission status** | Whether the runtime app's token carries `AuditLogsQuery.Read.All`. It says *Not checked yet* until the importer first picks the backfill up. |
| **Slices completed / total** | A slice is one search, normally one UTC day. The total changes as days are split into smaller searches or recorded as gaps. |
| **Queries in flight** | Searches submitted and not yet fully imported, at most four. **Current slice** is the oldest of them. |
| **Records imported / seen** | *Seen* is what the searches returned, and *imported* is the interactions written, including partly saved ones it completed. The difference is the records already present, people outside `UserGroupsFilter`, and any record that couldn't be read. |
| **Records already present** | Interactions already in the database with their Copilot details, which are skipped. Expect plenty for the last week, which the live import has already covered. |
| **Completed days (most recent 12)**, **Failed days**, **Incomplete days** | Whole UTC days searched, and the days with gaps. See [When a backfill finishes](#when-a-backfill-finishes). |
| **Last error** | The most recent problem. Not every error stops the backfill: see [Backfill errors](#backfill-errors). |

**Cancel** stops the backfill during the importer's current or next cycle. Whatever it has already imported stays. Searches it has already submitted aren't withdrawn: Microsoft finishes them, and the backfill ignores the results.

### Duration and the tenant's Audit Search allowance

Audit Search is shared by everything in your tenant that uses it, including Microsoft Purview's own audit search, SIEM connectors and other tools. Microsoft gives each tenant a baseline of at least **200 search submissions in any rolling 24 hours** (see [Microsoft Graph service limits](https://learn.microsoft.com/en-us/graph/throttling-limits#security-audit-log-query-service-limits)). The backfill is deliberately gentle with it:

- It budgets **at most 100 successfully accounted searches in a rolling 24 hours**, leaving room within the baseline for other callers. When the recorded budget reaches 100, it waits for its oldest submissions to drop out of the 24 hours.
- It searches **one UTC day per search, newest first, with up to four searches running at once**. A day with more records than one search can return (at least a million) is split into four six-hour searches, and a six-hour search that is still too big is split into hours.
- If Microsoft throttles a submission (`429`), it stops submitting for as long as Microsoft asks, and for **at least 15 minutes**. It keeps collecting the searches already running, and the throttled search doesn't count as a failed attempt.
- If a submission fails for another reason, such as a Microsoft outage, a network error or a timeout, it stops submitting for **5 minutes**, then 10, 20, 40 and at most 60 if submissions keep failing, and goes back to normal once one succeeds. The failed search counts as one of its three attempts. A backfill only finishes when every day has been searched or recorded as a gap, so an outage makes it slower, never shorter.
- It uses an **eight-minute soft budget in each importer cycle**, after the live import. A single HTTP request or SQL commit can exceed that budget and delay the next normal cycle; it is neither a hard deadline nor a zero-impact guarantee. Between cycles, Microsoft carries on running the searches already submitted.

The 100-a-day limit and any pause apply to the backfill feature as a whole, not to one backfill: they're kept in one shared record in the `AnalyticsState` table, so cancelling a backfill and starting another doesn't reset them.

**Preview accounting limit:** a remote submission and local durable state writes are not one transaction. Exactly-once quota accounting through a crash immediately after the remote POST, and distributed multi-worker atomicity, have not been proven. The local budget is not a guarantee that no unrecorded request reached Microsoft.

So a full 180 days, about 181 searches, can't finish in less than a day: after its first 100 searches the backfill has to wait for the 24 hours to roll on before it submits the rest. Allow about two days. Slow searches, long importer cycles and days that have to be split all make it longer.

### Local hardening and validation status (unreleased)

Unreleased changes tracked in [PR #757](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/757) for #682 add cancellation checks before permissions, between submissions/queries and at page boundaries; already committed records remain intact. Waiting remote searches yield to the next normal cycle instead of sleeping through the remaining budget. Soft-budget expiry stops additional polls/submissions, but does not interrupt an already-running SQL commit.

Saved job state repairs a failed shared-ledger mirror before another submission, including when a replacement job inherits that recovery state. This covers tested partial-write recovery, **not** the unproven remote-POST-before-any-durable-write crash window above.

Malformed/non-array Graph page envelopes fail visibly. Mixed valid/malformed records finish with an `unrecognisedAuditData` gap and mapping counters rather than clean completion. A continuation 401/403 is reported as `graphAccessDenied`; only rejected/expired 400/410 continuations use the existing first-page replay through normal de-duplication.

Partial-save recovery also covers interactions inside the live import's recent-event cache window. After verifying that the interaction has no Copilot details, backfill can re-stage its audit record to save the missing details. User-group and URL filters, within-batch de-duplication, and other workloads' normal duplicate checks still apply. Complete Copilot interactions are skipped, not rewritten.

Retryable slice failures retain their underlying exception in the private importer log. The portal and durable job keep sanitized error details, not raw database errors; use the private log to distinguish a failed save from an empty Microsoft response.

**Keep Preview.** Transport fixtures do not prove a real tenant's `AuditLogsQuery.Read.All` grant, operation filtering, retention or actual response shape. Those criteria and an accepted deployed live-import impact envelope remain outstanding.

An earlier production-schema **synthetic LocalDB baseline** imported 200,000 users/interactions in about **65 minutes**; concurrent normal-persistence probes of 100 synthetic events reached **44.9 seconds**. Resource-metadata network enrichment was disabled. That binary preceded the final cancellation/ledger and recent-cache recovery changes. These are historical local contention findings, **not** current-source scale proof, Azure SQL throughput promises or controlled before/after live-import evidence.

A separate two-million-interaction memory fixture exercises parsing, state and ID-only persistence; its throughput must not be substituted for SQL performance.

The unreleased `Benchmarks\Invoke-CopilotAuditBackfillEvidence.ps1` runner now creates a newly named dedicated LocalDB instance **and** catalog and refuses catalog reuse. Release persistence uses instance-global staging tables: separate databases alone do not isolate parallel importers. The runner stops only its own instance, never drops/resets a catalog, and restores the original test configuration byte-for-byte. It defaults to installed LocalDB version `15.0` (SQL Server 2019); `-LocalDbVersion` selects another installed version. Build the Release test assembly before running:

```powershell
.\Benchmarks\Invoke-CopilotAuditBackfillEvidence.ps1 -RegressionOnly -ResultsDirectory <private-results>
.\Benchmarks\Invoke-CopilotAuditBackfillEvidence.ps1 -SqlRegressionOnly -ResultsDirectory <private-results>
.\Benchmarks\Invoke-CopilotAuditBackfillEvidence.ps1 -SqlScale -SqlDays 5 -ResultsDirectory <private-results>
```

SQL scale exercises the production database upgrader, Graph-record mapper, backfill orchestration, existing-event query and audit staging/merge persistence. Its source is synthetic, not Microsoft Graph, and its state/ledger is in memory, not Azure Table. Five days generate 200,000 fictional users and one million interactions, with one Unicode resource per user repeated across days and distributed synthetic event IDs. Resource-metadata network enrichment is disabled. This uniform fixture is not a model of every tenant's traffic distribution.

The harness records elapsed import time, used data/index pages per table, and paired 100-event normal-persistence probes: a warmed serial probe immediately before a concurrent probe while a backfill batch is active. It excludes the initial cold probe and retains each pair, rather than hiding growth-dependent contention in one median. Probes have no resource children; storage includes those probes and is **used pages**, not allocated database/log file size. Existing-event query timings cover 100, 1,000 and 5,000 IDs at 0%, 10% and 100% overlap, using five warmed measurements after discarding the first.

**The current-source million-interaction run did not complete.** The harness is available, but completed SQL throughput, storage-growth delta, paired writer timings and overlap-selectivity evidence are not established. It does not prove no live-import impact, a complete normal-import cycle, or deployed Azure SQL capacity. Keep results private and synthetic. Do not run the experiment against a deployed analytics database.

### What must pass before Preview is removed

1. In an explicitly approved Global-service test tenant/runtime application, prove app-only `AuditLogsQuery.Read.All` access, the `CopilotInteraction` operation filter, retention and actual payload shapes. Broader audit access requires a separate administrator consent decision; the installer does not grant it automatically.
2. Run one bounded historical query through terminal status and privately compare authorized response shapes with the parser. Agree a query/page/time budget first; preserve raw responses privately.
3. Exercise cancellation/restart and an overlapping live/backfill interval in the same deployment. Synthetic parser, paging, recovery and resume tests do not replace live-service proof.
4. Measure and accept a deployed normal-import impact envelope. Backfill runs inline after live import with an eight-minute **soft** budget; an in-flight request or SQL batch can exceed it. Trial a small history window off peak and monitor cycle completion and SQL CPU/Data IO/Log IO.
5. Resolve or explicitly retain the remote-POST-before-durable-write crash-window and distributed multi-worker atomicity limitations. Saved-job/shared-ledger repair is not exactly-once remote submission accounting.

### When a backfill finishes

| State | What it means | What to do |
|---|---|---|
| **Completed** | Every slice was searched and imported. | [Check the result](#checking-a-backfills-result). |
| **Completed with gaps** | It finished, but some days aren't complete. A **failed day** had a search that still failed after three attempts: Microsoft reported it as failed, it couldn't be submitted or its results couldn't be read, or it was still unfinished 24 hours after it was submitted. An **incomplete day** had an hour that still returned more records than one search can, so part of that hour is missing. | For failed days, start a new backfill with **Earliest date** on or before the oldest failed day. Incomplete days only happen in very large tenants, and searching again won't fill them. |
| **Failed** | It stopped because of something that affects every day; **Last error** says what. What it imported before stopping stays. | Fix the cause, then start a new backfill. |
| **Cancelled** | An administrator cancelled it. What it imported stays. | Nothing. |

A new backfill can't target only the affected days. It searches every day from its earliest date up to the moment you start it, and skips what's already there, so choose the latest earliest date that covers the gap.

On **Administration → Service health**, the backfill has its own row under **Component health**, *Copilot audit backfill*. Queued, running, completed and cancelled backfills report **Healthy**. A failed backfill, or one that completed with gaps, reports **Degraded**, never Unhealthy, because the backfill is optional; that also makes Service health's overall status Degraded. It stays Degraded for seven days after the backfill finished, unless a later backfill replaces it. After that it reports Healthy again, with a note to review the last result on the backfill page.

### Backfill errors

| Last error | Does it stop the backfill? | What to do |
|---|---|---|
| *The runtime app is missing AuditLogsQuery.Read.All.* | Yes | Grant the permission and consent, give it an importer cycle, then start a new backfill. |
| *Copilot audit import is switched off.* | Yes | Switch the `Copilot` import back on, then start a new backfill. |
| *Microsoft Graph refused the Audit Search request with 401 or 403.* | Yes | Check that `AuditLogsQuery.Read.All` is still consented, then start a new backfill. |
| *Microsoft Graph rejected the Audit Search query shape.* | Yes | Graph answered `400 Bad Request`, so the backfill needs changing for your tenant. [Open an issue](https://github.com/pnp/Microsoft365-Analytics-Insights/issues). |
| *Microsoft Graph returned audit records, but this build did not recognise their Copilot auditData format.* | Yes | [Open an issue](https://github.com/pnp/Microsoft365-Analytics-Insights/issues) before you try again. |
| *Microsoft Graph throttled Audit Search query submissions.* | No | Nothing. It pauses and carries on. |
| *Microsoft Graph Audit Search reported a failed query.* | No | Nothing. The same message covers a search that couldn't be submitted, or was still unfinished 24 hours after it was submitted. Each search is tried up to three times in all, and a day that still fails is listed under **Failed days**. |
| *A Microsoft Graph Audit Search slice was still truncated after splitting to hours.* | No | Nothing. That day is listed under **Incomplete days**. |
| *The backfill failed unexpectedly. Check the web job logs.* | No | Despite the wording, the backfill carries on next cycle. If the error keeps coming back, look for the exception in Application Insights. |

The page can also show an error of its own, at the top. *Backfill state could not be read or saved in Azure Storage.* means the web app couldn't reach the `AnalyticsState` table: check the `Storage` connection string, that the storage account's Table service is reachable, and the runtime service principal's *Storage Table Data Contributor* role. *A Copilot audit backfill is already running.* means one was started since the page last refreshed; only one runs at a time.

### What a backfill writes, and what it doesn't

- **The same as the live import.** Backfilled interactions go through the live import's own save path. They get the same Copilot detail rows, agent classification, accessed resources, and meeting and file details, and appear in the Copilot reports on their original dates. The same [user scope](Configuration%20Reference#restricting-imports-to-entra-groups-usergroupsfilter) applies: people outside `UserGroupsFilter` aren't imported, and people removed by the [user-scope purge](Web%20Portal#purging-people-outside-the-scope) aren't brought back while the scope stays as it is.
- **Compiled profiling weeks aren't updated.** The weekly profiling tables behind the [Activity & Usage Analytics](Analytics) reports compile each week once, so weeks compiled before the backfill keep their old Copilot figures. Recompile those weeks afterwards: see [Rebuilding profiling data → Option 1](Rebuilding%20Profiling%20Data#option-1-recompile-a-range-of-weeks).
- **No duplicates.** Before writing, it checks whether each interaction is already in the database with its Copilot details (a `copilot_chats` row), skips those and counts them as *Records already present*. The save itself never creates duplicate rows either, so the overlap with the live import, which always includes the last week, is harmless, and so is running a backfill again.
- **Complete interactions stay as they are.** An interaction that's already there with its Copilot details is skipped whole, so the backfill doesn't fill in the [fields captured since build 1807](#fuller-audit-field-capture) on older rows.
- **Partly saved interactions are completed.** An interaction whose audit record was saved without its Copilot details, for example because a save was interrupted, doesn't count as already present: it's saved again and the missing details are written. So running a backfill again also repairs those, apart from roughly the last week, where the import's own duplicate check still counts them as done.
- **Its searches are labelled.** Each one is named *M365 Analytics Insights Copilot backfill* followed by its UTC time range, so you can recognise them if they show up in Microsoft Purview's audit search list.

### Backfill privacy

- It stores the same data as the live import, from the same audit records. Copilot audit records contain no prompt or response text, and none is stored.
- Its own telemetry in Application Insights, the `CopilotAuditBackfill` custom events and the `HealthCheck` events for the `CopilotAuditBackfill` component, carries only counts and state or error codes: no audit payloads, sign-in names, tenant IDs, record IDs or search IDs. As with every Graph import, a failing request can still appear with its URL in the importer's general error logs.
- The backfill's record in `AnalyticsState` holds its window, progress and gaps, and the sign-in name of the administrator who started it. Microsoft Graph errors are kept as the HTTP status and Graph error code, without request URLs. A backfill's record is kept for 180 days after it last changed.
- **`AuditLogsQuery.Read.All` can read your whole unified audit log**, every workload, not only Copilot. The backfill only asks for Copilot interactions, and nothing else in the solution uses the permission, so you can remove it once you no longer need the backfill.

### Checking a backfill's result

The page marks the backfill **Preview** and says: *"This backfill uses a newer Microsoft Graph API whose results have not been verified on every tenant. After the first days complete, check that the imported counts match what you expect before relying on the backfilled history."*

To check, count interactions per UTC day before and after:

```sql
SELECT CAST(time_stamp AS date) AS [day], COUNT(*) AS interactions
FROM dbo.copilot_chats
WHERE time_stamp >= DATEADD(day, -180, SYSUTCDATETIME())
GROUP BY CAST(time_stamp AS date)
ORDER BY [day];
```

Days that were missing should now have counts in line with the days around them. To compare a day with the source, run a Microsoft Purview audit search for that day's Copilot interactions; expect fewer here if `UserGroupsFilter` is set. If the counts look wrong, [open an issue](https://github.com/pnp/Microsoft365-Analytics-Insights/issues).

Its milestones are also recorded in Application Insights:

```kql
customEvents
| where name == "CopilotAuditBackfill"
| project timestamp, Outcome = tostring(customDimensions.Outcome), State = tostring(customDimensions.State),
          ErrorCode = tostring(customDimensions.ErrorCode),
          Imported = toint(customMeasurements.RecordsImported), Seen = toint(customMeasurements.RecordsSeen)
| order by timestamp desc
```

`Outcome` is `started`, `throttled`, `submissionBudgetPaused`, `truncated`, `sliceFailed`, `sliceIncomplete` or `cycleError` along the way, and the final state at the end.

## What is Tracked

The engine stores Copilot audit records and categorises each by its interaction context. A logical turn can produce more than one record; 1852's [turn-counting rules](#how-a-copilot-studio-agents-turns-are-counted) prevent those extra records from inflating report counts.

### 1. Chat-Only Interactions

When a user interacts with Copilot without any file or meeting context (e.g. a general question in Teams chat or Bing).

| Field | Description |
|-|-|
| Date/time | When the interaction occurred (UTC). |
| User | The user who initiated the interaction. |
| App host | Which Copilot surface was used (e.g. Teams, Word, Excel, Outlook, Bing, M365App, etc). |
| Agent | The Copilot agent involved, if any, with what kind of agent it is and who made it (see [Agent type](#agent-type-who-made-it-and-what-kind-it-is)). |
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

**Calculation fix shipped in 1852; no historical estimate backfill.** A stored zero from an older build is not evidence that Microsoft billed nothing. This estimate is a model over audit fields, separate from actual consumption and Azure currency.

For interactions with a **custom-engine** agent, the engine estimates the number of **Copilot Credits** consumed based on the Microsoft Copilot Studio billing model. This is an estimate from the audit log, not a bill: the **[Agent costs](Agent%20Costs)** page shows what Microsoft actually charged.

| Billing Category | Credits | How Detected |
|-|-|-|
| Generative answer | 2 per response | Response messages that are not prompts. |
| Tenant Graph grounding | 10 per grounded answer | Accessed resources from SharePoint, OneDrive, Email, or Teams. |
| Agent action (e.g. deep reasoning) | 5 per action | `DEEP_LEO` model detected in `ModelTransparencyDetails`. |

The credit estimate is stored both as a total (`copilot_chats.copilot_credit_estimate_total`) and as a JSON breakdown per event (`copilot_credit_estimate_json`).

**Which interactions are priced.** Whether an interaction is priced at all depends on the [agent's type](#agent-type-who-made-it-and-what-kind-it-is), and the JSON records the reason in `AgentCreditBasis`, so a genuine 0 can be told apart from one that was never assessed:

| `AgentCreditBasis` | Meaning | Credits |
|-|-|-|
| `CustomEngine` | A custom-engine agent, such as a Copilot Studio agent. Priced as above. | As above |
| `NoMessages` | A custom-engine agent, but the record carries no messages, so there is nothing to price. Copilot Studio writes its own record for every turn like this. In Microsoft 365 Copilot the same turn is logged again, with its messages, and that record carries the estimate — so a turn is never priced twice. Turns in Teams and the Copilot Studio test pane have only this record, so they are not priced. | 0 |
| `Declarative` | A declarative agent, such as a Copilot Studio declarative agent or a SharePoint agent. The model does not price declarative agents. | 0 |
| `MicrosoftAgent` | One of Microsoft's own agents, such as Cowork. The model does not price them — which is not the same as saying they use no credits. | 0 |
| `NotAssessed` | The audit record does not say what kind of agent it is, so it was not assessed. Count these to see how much agent use the estimate cannot cover. | 0 |
| `NoAgent` | Ordinary Microsoft 365 Copilot use, with no agent. Not billed in Copilot Credits. | 0 |

Declarative agents used by people **without** a Microsoft 365 Copilot licence are not priced. Whether they should be is a billing question the estimate does not try to answer.

> **Estimates were 0 from Stable build 1552 until the fix for [#639](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/639).** In those builds the importer never worked out what kind of agent an interaction used, so every agent interaction was stored with an estimate of 0. Estimates already stored are **not** recomputed. Rows written after the fix carry `"CostModelVersion": "1.2.0.0"` and an `AgentCreditBasis`; older rows carry an earlier `CostModelVersion` and no `AgentCreditBasis`, which is how to tell them apart.

Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management>

## App Hosts

The `AppHost` value indicates which Copilot surface the user was interacting with. Known values include:

Assist365, Bing, BashTool, DevUI, Excel, Loop, M365AdminCenter, M365App, Office, OneNote, Outlook, Planner, PowerPoint, SharePoint, Stream, Teams, VivaCopilot, VivaEngage, VivaGoals, Whiteboard, Word.

A Copilot Studio agent's own runtime logs its channel instead: `m365copilot` (Microsoft 365 Copilot), `Microsoft Teams` and `Copilot Studio` (the maker's test pane). See [how a Copilot Studio agent's turns are counted](#how-a-copilot-studio-agents-turns-are-counted).

## Agent type: who made it and what kind it is

Each agent is described by two separate answers, because one yes/no flag cannot hold both: an agent built in Copilot Studio as a declarative agent is **customer-built** but not **custom-engine**, and Cowork is **Microsoft's** but not declarative.

- **Origin** — who made the agent: **customer-built** (your organisation), **Microsoft**, or **unknown**. This is what the Copilot Adoption **Agents** tab and its Excel export show in the *Type* column, and what `is_custom_agent` stores.
- **Kind** — **declarative**, **custom-engine**, or **unknown**. This decides whether the [credit estimate](#credit-estimation) prices an interaction.

The importer works both out from the shape of the identifiers on each audit record. Anything it does not recognise is **unknown** — it never guesses, so a new kind of identifier from Microsoft shows up as an unknown count rather than as agents filed under the wrong heading.

| Identifier on the audit record | Kind | Origin | Why |
|-|-|-|-|
| `AgentId` starts `CopilotStudio.Declarative.` | Declarative | Customer-built | [Documented by Purview](https://learn.microsoft.com/en-us/purview/audit-copilot) |
| `AgentId` starts `CopilotStudio.CustomEngine.` | Custom-engine | Customer-built | Documented by Purview |
| `AppIdentity` (or an agent keyed on it) is `Copilot.Studio.{environment}-{schema name}`, in the default environment or any other | Custom-engine | Customer-built | Copilot Studio's own record of a turn |
| `AgentPlatform` is `CopilotStudio`, or `AppIdentity` starts `Copilot.Studio.CustomEngine.T_` | Custom-engine | Customer-built | The two records Copilot Studio and Microsoft 365 Copilot write for a Copilot Studio agent |
| `TargetAgentName` is present | Custom-engine | Customer-built | Except on the identifiers in the last row, which have also been seen on Microsoft's own agents |
| Any other `Copilot.Studio.*` AppIdentity, or `CopilotStudio.*` agent ID | Unknown | Customer-built | Purview documents both prefixes as agents created through Copilot Studio |
| `SPO_…` or `SharePointAgents.Declarative.SPO_…` | Declarative | Unknown | A SharePoint agent. One a user built and a site's ready-made agent can share the prefix |
| `Copilot.M365Copilot.…` (for example Cowork) | Unknown | Microsoft | A vetted list of Microsoft's own agent identifiers |
| `BuiltIn_…`, `T_…`, `P_…`, a single word, or a bare GUID with nothing else to go on | Unknown | Unknown | Not enough evidence either way |

### What `copilot_agents.is_custom_agent` means

| Value | Meaning |
|-|-|
| `1` | **Customer-built.** |
| `0` | **Microsoft's own agent.** |
| `NULL` | **Not known.** The importer could not tell from the audit records it has seen for this agent. |

A later record that has nothing to go on (`NULL`) never overwrites a value that is already known.

**Older rows are not reliable, so don't read them on their own.** Before Stable build 1552 the flag was set only for agents keyed on their `AppIdentity`; from 1552 until the fix for [#639](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/639) it was never set, so every agent first seen in those builds has `NULL`, and a `0` from any older build does not mean "Microsoft's". An agent that is used again after the upgrade gets whatever value its new records support. The Copilot Adoption area does not depend on the stored value: it works out each agent's origin from its `agent_id` when the report runs, and only uses a stored `1` to settle an ID it cannot place by itself. So every agent with a recognisable ID is labelled as soon as you upgrade, with no data migration, and the rest show as *Unknown* until a new record identifies them.

**Power BI.** The *Copilot Activity Dashboard* and *Copilot Agent Interactions* templates (`reports/Copilot/*.pbit`) read `is_custom_agent` directly, so they inherit the meaning above: `1` is customer-built, `0` is Microsoft's, and `NULL` — which these templates may show as *(Blank)* — is unknown, **not** Microsoft's. Agents first seen between Stable build 1552 and the fix stay `NULL` until a new record identifies them; the Copilot Adoption area is the better source for an agent's origin. *Copilot Agent Interactions* also reads the credit estimate columns; see the note under [Credit estimation](#credit-estimation) about estimates stored before the fix.

To see how your own agents break down (please don't post the results anywhere public):

```sql
SELECT CASE is_custom_agent WHEN 1 THEN 'Customer-built' WHEN 0 THEN 'Microsoft' ELSE 'Not known' END AS stored_origin,
       COUNT(*) AS agents
FROM dbo.copilot_agents
GROUP BY is_custom_agent;
```

## How a Copilot Studio agent's turns are counted

*Turn pairing shipped in Stable 1852; issue [#699](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/699), phase 2. The rules in this section describe that build. The [unreleased historical-repair work](#historical-evidence-repair-unreleased) below changes rapid-prompt handling; a whole-history repair is not included in 1852.*

One turn with a Copilot Studio agent can produce more than one audit record. The importer keeps **every** record, then lists the extra ones in `copilot_chat_duplicates`, so that every figure counts the turn **once**.

| Where the agent was used | Audit records per turn | What is counted |
|-|-|-|
| **Microsoft 365 Copilot** | Two. The Copilot Studio runtime logs one (`AppHost` `m365copilot`, no messages), and Microsoft 365 Copilot logs another a few seconds later (`AppHost` `Office`, with the agent's name, the messages and the credit estimate). | The Microsoft 365 Copilot record. The runtime record is listed as its **twin**. The turn appears under `Office`, like every other Microsoft 365 Copilot turn, and not under `m365copilot` as well. |
| **Teams** | One runtime record (`AppHost` `Microsoft Teams`), occasionally followed by an extra one a few seconds later (cause unknown). | The first record. A runtime record logged **within 10 seconds** of the previous one, in the same conversation with the same agent and user, is treated as part of the same turn. |
| **Copilot Studio test pane** | One runtime record (`AppHost` `Copilot Studio`), and one each time the maker opens or reloads the agent's overview or Channels page. | **Maker testing** — see below. |

**How the two Microsoft 365 Copilot records are matched.** They share only the conversation id (`CopilotEventData.ConversationId`); their thread ids differ. A runtime record and a Microsoft 365 Copilot record are a pair when they have the same agent, the same user and the same conversation, and the Microsoft 365 Copilot record was logged within **2 minutes** after the runtime record (or up to 5 seconds before it, for clock skew). Microsoft 365 Copilot's record has been seen 3–8 seconds after its twin, so 2 minutes leaves room for a slow answer. Pairs are **one-to-one**, and each record pairs with the nearest candidate, so several quick prompts in one conversation pair turn for turn. It doesn't matter whether the two records arrive in the same import cycle or in different ones, in either order, or are re-imported: whichever arrives second completes the pair, and nothing already paired is paired again.

**What still counts in full.** An unpaired runtime record remains a turn in overall Copilot-use measures. Agent measures still exclude maker testing as described below. If a Microsoft 365 Copilot twin arrives later, its turn moves from `m365copilot` to `Office`, rather than becoming a second turn.

**Accessed resources and DLP blocks** are counted once per turn too. Both records of a pair can list the same resource (a web-search result has been seen on both), and both can carry the same Copilot DLP block. A resource or block that only one record lists still counts.

**Repair of stored DLP copies is bounded.** When an import batch revisits a turn, the importer also removes identical stored Copilot DLP copies across its counted record and duplicate constituents, including existing Teams echoes and already-mapped pairs. Identity includes policy, rule, action, resource name/type, sensitivity label and blocked state; different or previously unique evidence survives. Re-importing converges without deleting unrelated turns or other workloads' DLP events. It is **not a whole-history purge/backfill**: old copies outside the affected batch neighbourhood remain until those turns are re-read. This repair is separate from the additive schema migration and adds no new migration or setting.

**Maker testing.** Chats in the Copilot Studio test pane (`AppHost` `Copilot Studio`) are kept, but they are left out of every **agent** figure — agent users, interactions, active days, apps used, the Keep / Review / Retire verdict, Top agents, agents used per person — and out of the **"by app"** charts and **licence activity**. Copilot Studio's own Monitor page leaves test-panel activity out of its analytics for the same reason. A maker's test chats still count as Copilot use in their own interactions and active days. An agent that has only ever been tested is not in the agent inventory.

> **Interactions imported before this change are not paired.** Their conversation id was not stored, so a Microsoft 365 Copilot turn imported earlier still counts twice. The importer fills in the conversation id of any event it re-reads within its look-back window (`DaysBeforeNowToDownload`), so the last few days before the upgrade are paired as well.

> **A limitation in Stable 1852's Teams handling.** A genuine second prompt sent within 10 seconds of the previous one in the same Teams conversation is counted as part of the previous turn. Timing alone does not establish that two records are echoes. The unreleased change below removes this heuristic rather than silently discarding potentially distinct prompts.

To see how much this affects your own tenant, run against your database (don't post the results publicly):

```sql
-- Extra audit records, by reason: 1 = runtime twin of a Microsoft 365 Copilot record, 2 = extra runtime record
SELECT reason, COUNT_BIG(*) AS records
FROM dbo.copilot_chat_duplicates
GROUP BY reason;

-- Maker testing in the Copilot Studio test pane
SELECT COUNT_BIG(*) AS test_pane_interactions
FROM dbo.copilot_chats
WHERE app_host = N'Copilot Studio';
```

## Historical evidence repair (unreleased)

**Merged into `dev` in [PR #756](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/756) for #639 and #699; not yet released and not functionality shipped in Stable 1852.** The repair and legacy-report changes are in the release candidate. Synthetic SQL/API tests do not establish a successful deployed repair, a validated final command-line launch or a Power BI Desktop refresh.

The proposed repair replays only retained `audit_events.event_data` into the existing importer/merge path. It makes **no Graph calls** and adds no schema migration. It cannot recover original top-level `AgentId`, `AppIdentity` or `AgentPlatform` fields that were discarded, missing response counts, deleted DLP evidence or conversation identifiers that were never retained. An inventory label, a bare GUID, a thread id or a nearby timestamp is not a substitute for those facts.

For credits, only supported retained evidence proving a positive custom-engine estimate can repair a recognised old zero without `AgentCreditBasis`. Nonzero, current, future, unsupported and ambiguous estimates stay untouched. Replay counts are **not credit-recovery counts**; unknown and unrecoverable outcomes must remain visible. Customer-built/Microsoft/Unknown origin remains separate from billing kind, and a legacy stored false flag does not prove Microsoft origin.

For turns, the local changes remove the same-host ten-second suppression and restore its unsupported reason-2 mappings without deleting chats or moving resources. Rapid genuine prompts remain separate. Some actual same-host repeats may consequently remain counted: persisted timing alone cannot distinguish them. Retained conversation evidence can seed cross-host pairing, but historical repair accepts **mutually unique candidates only**; overlapping candidates stay unpaired. Resources unique to either constituent remain attributed to the counted turn.

### Operator procedure to validate before release

The opt-in command processes **one bounded batch per invocation**, over an explicit UTC half-open window: the start is included and the end excluded. The local limits are 500 chats, 1 MiB (1,048,576 bytes) per retained payload and 8 MiB (8,388,608 bytes) buffered retained text. SQL uses `DATALENGTH`; the text buffer counts UTF-16 code units at two bytes each. These are text limits, **not total process-memory limits**. Invalid, unsupported and oversized payloads are explicitly skipped rather than guessed. For example, after creating an approved private checkpoint directory:

```powershell
# Synthetic dates and path: replace only in your private operating environment.
.\SPOInsights.WebJob.Office365ActivityImport.exe --repair-copilot-history `
    '2000-01-01T00:00:00Z' '2000-02-01T00:00:00Z' `
    'C:\Private\Contoso\copilot-history.json'
```

Use the importer's own approved runtime configuration. This command **writes to the configured database**; it is not a read-only diagnostic. Do not run it against a deployed database until the implementation has passed release validation and the maintenance operation is approved. Checkpoint preflight rejects locations inside Git worktrees, including ignored directories and linked worktrees, before configuration/target access or checkpoint creation. Reparse-point paths are also rejected; use a real private directory, not a junction into a repository.

Repeat with the same target, window and checkpoint to resume, until an invocation reports `Scanned=0`. The checkpoint records every timestamp/user/event ordering component, is target/window-bound and exclusively locked, and is published atomically only after a successful batch. A failed pairing or merge must leave the successful checkpoint unchanged. The state contains internal record/user identifiers: keep it private, outside Git, and never paste it into an issue, screenshot or documentation.

Global origin and reason-2 repairs are **separate bounded normal-import self-healing operations**. Repeating the replay command does not globally drain those repairs; it revisits only selected and nearby records. A completed replay checkpoint must not be reported as proof that all three repair paths have completed.

An ascending checkpoint can miss historical inserts or repairs made behind it while it runs. After such writers settle, perform **a new complete pass with a new checkpoint** over the same window; one completed pass is not proof that all history was recoverable. Monitor plans, reads and elapsed time at large-tenant scale, use an approved maintenance window, and do not treat bounded writes as a performance benchmark.

The matching local Power BI template changes distinguish missing estimates from zero or actual billed consumption, preserve positive legacy estimates with explicit legacy provenance, show tri-state origin, exclude maker testing from agent figures and count paired turns once. Weekly profiling preserves resource metadata from either constituent. Updating the procedure does **not** update compiled weeks: explicitly remove/recompile the affected weeks using [Rebuilding profiling data](Rebuilding%20Profiling%20Data), then refresh and visually verify the intended template. Those final desktop/operational checks remain outstanding.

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

> **Rows imported earlier are not filled in.** Office 365 Management Activity API content is only retrievable for about **7 days**, so these fields are populated for **newly imported interactions only**. Interactions imported before you upgrade keep `NULL` values and no child rows, and there is no way to recover them. The longer you leave the upgrade, the larger the gap in the middle of your history. The [Copilot audit backfill](#backfilling-older-copilot-history-preview) doesn't change this: it skips interactions that are already in the database with their Copilot details, so it doesn't fill these fields in.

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

**Microsoft's per-user Cowork usage report is not imported.** It is only a page in the Microsoft 365 admin centre (**Copilot → Cowork → Usage**), with a CSV export, and has no Graph API. Builds 1833 to 1846 tried to import it from a Graph function that doesn't exist; see [Known issues](Known%20Issues#daily-graphhttp-400-exceptions-for-getmicrosoft365copilotcoworkusageuserdetail). Copilot Adoption counts Cowork from the audit feed instead, as interactions.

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
| `copilot_chats` | Core interaction record: app host, agent, credit estimate, thread ID, conversation ID, client region, log version. Links to `audit_events`. |
| `copilot_chat_duplicates` | The audit records that are an extra record of a turn counted on another record — see [how a Copilot Studio agent's turns are counted](#how-a-copilot-studio-agents-turns-are-counted). |
| `copilot_event_files` | File context: name, extension, URL, site. First file context only. |
| `copilot_event_meetings` | Meeting context: links to `online_meetings`. First meeting context only. |
| `copilot_event_contexts` | **Every** context on the interaction, unresolved and verbatim. |
| `copilot_event_context_types` | Lookup for context types (`docx`, `TeamsMeeting`, …). |
| `copilot_agents` | Agent definitions: name, agent ID, and whether the agent is customer-built (`is_custom_agent`: `1` customer-built, `0` Microsoft's, `NULL` not known — see [Agent type](#agent-type-who-made-it-and-what-kind-it-is)). |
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

**Available in 1852.** These are audit-derived safety/grounding observations, not a prompt-text classifier or a compliance guarantee.

Below the DLP tables, the page shows the prompt-safety and grounding signals Microsoft records on every Copilot interaction, for the same period and narrowed by any filter an administrator has applied to your reports, like the rest of the page. After applying the [normal release migration chain](Updating%20the%20solution#exact-migration-and-manual-script-order), it needs **no additional permission, toggle or migration**: every value comes from the Copilot audit records the `Copilot` import already stores. Everything shown is an aggregate, so it needs no portal role beyond signing in.

Here **interaction means a counted turn**, not each raw audit row. The counted record anchors its date and user scope. Signals, models and plugins from **all** its duplicate constituents are retained, including evidence just outside a date boundary; an inside echo does not pull an outside counted turn into the period. Identical resource accesses are reduced on their full identity (resource id, name, site URL, type, sensitivity label, action and list-item id), with their XPIA flags combined before counting. A positive flag on any constituent survives, explicit false is reported clean, and all-missing flags stay unknown.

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

No index carries the jailbreak or XPIA flag. Loading this section reads `copilot_event_messages` and `copilot_event_accessed_resources` and joins them to the period's interactions. The turn-aware queries in 1852 also retain the evidence from each constituent record while counting a paired turn once.

**Historical benchmark, not a timing guarantee for the 1852 queries:** before turn pairing, a synthetic tenant of 200,000 users (4 million interactions over 180 days, 8.4 million messages and 7 million accessed resources) took about **6 seconds for a 28-day period and 11 seconds for 90 days** on single-core SQL Server Express LocalDB. Those measurements do not establish the performance of the new canonical-turn queries or of your deployment. Query plans, hardware and retained history affect the result; measure the released version on a synthetic or approved test copy before setting timeouts or capacity expectations. Retaining more Copilot history can increase the cost even when the selected period stays the same.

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

The Graph-based Copilot features need their own permissions on top:

- **`Reports.Read.All`** — for [Copilot usage reports](#copilot-usage-reports).
- **`AiEnterpriseInteraction.Read.All`** — for [Copilot AI interaction history](#copilot-ai-interaction-history-prompt-history). **Not granted by the installer**; needs explicit admin consent.
- **`AuditLogsQuery.Read.All`** — only for the optional [Copilot audit backfill](#backfilling-older-copilot-history-preview) (Preview). Microsoft Graph application permission. **Not granted by the installer**; needs explicit admin consent, which for a Microsoft Graph application permission means a Privileged Role Administrator. It can read your whole unified audit log, so consider removing it once you no longer need the backfill.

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
