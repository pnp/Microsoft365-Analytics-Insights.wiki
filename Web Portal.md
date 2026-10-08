# The web portal

The solution ships a web portal — the ASP.NET **Web** app service — that everyone signs in to with Entra ID (Azure AD). It serves two very different audiences, so it is split into two areas that you switch between in the header:

| Area | Who it's for | What it answers |
| --- | --- | --- |
| **Insights** | Adoption / business owners, report consumers | *What is the data telling us?* |
| **Administration** | IT operators, whoever installed the solution | *Is the service running, and what is it pointed at?* |

The portal opens on **Insights**. Each area has its own left-hand navigation; switching areas keeps you signed in and does not reload the page.

> **Who can see what.** Anyone who can sign in sees the **Insights** area's aggregate figures. The **Administration** area needs the **Administration** permission, and data about individual people — per-person lists, named rankings and their exports, plus the user filter that can narrow figures to a few people — needs **See PII**. Both are Entra ID app roles on the runtime app registration (`Portal.Administration` and `Portal.SeePII`), enforced from Stable build 1846. They are independent: Administration does not include See PII. You can also limit who may sign in at all. See [Portal permissions](Portal%20Permissions).

---

## Insights

### Overview
The landing page. How much of each workload is in the database (audit events, web hits, Copilot interactions, users, and so on) and how fresh it is — the newest audit event and the newest web hit.

Use it as a quick "is data still arriving?" check. If the counts look wrong or the newest event is old, go to **Administration → Service health** for the reason.

### Reports
An in-app version of the Power BI reports, with a sub-area per workload. Workload charts appear when their import is **enabled** — confirm which imports are on under **Administration → Service configuration**.

Each area charts usage over a configurable window (the last 3 months by default).

### Copilot Adoption
Answers the two questions that decide Copilot spend:

- which **licensed** users are not getting value from their licence (as a graded score, not a yes/no); and
- which **unlicensed** heavy Microsoft 365 users have the strongest case for one.

Both lists export to CSV so they can be handed to department leads or attached to a licence request. The lists and their exports show individual people, and the page-wide user filter can narrow the figures to a handful of them, so all of these need **See PII**; without it the page shows the aggregate figures only.

For a walkthrough of the page and how to run a licence review with it, see the [Copilot Adoption user guide](Copilot%20Adoption%20User%20Guide).

If an administrator has named a leadership group, the **Analyst view** also compares that group's adoption with the tenant's. It shows totals only, to every reader, and is hidden below 10 licensed leaders. See [Leadership comparison](Copilot%20Adoption%20Leadership%20Comparison).

### Licence activity
Always visible, including when its user-metadata prerequisite is disabled. It provides an executive SKU overview, separate workload activity distributions and department/country breakdowns, plus a **People** tab — ranking, UPN/email search and bounded paging — for readers with **See PII**. Its own date controls support presets and a validated custom UTC range. **Export to Excel** saves the current bounded snapshot with coverage and interpretation notes. See [Licence activity](Licence%20Activity) for prerequisites and important data limitations.

### DLP impact

Where Microsoft Purview Data Loss Prevention policies stopped Microsoft 365 Copilot using content — which **agents** and which **people** were affected, how often, and which policies were responsible. Agent and person rows expand to show the individual policies behind their numbers; the person rows need **See PII**.

Blocked and **audited-only** are always separate columns, because a policy still in simulation matches without withholding anything; merging them would report users as blocked when they were not.

**This needs no extra API permission** — it reads the Copilot audit records the `Copilot` import already collects, which are the only place a DLP block can be attributed to a specific agent. A second, **optional** section shows tenant-wide DLP activity (Exchange, SharePoint/OneDrive, endpoints) and needs the `ImportDlp` toggle plus `ActivityFeed.ReadDlp` consent; it is kept separate because those records carry no agent identity.

See [Copilot → DLP impact on Copilot](Copilot#dlp-impact-on-copilot).

### Agent costs
What Microsoft billed for your Copilot Studio agents (Copilot Credits) by agent, environment and billing feature, plus optional Azure spend. It is empty until the opt-in **Copilot Studio credits** and/or **Azure costs** imports are enabled and granted permissions — see [Agent costs setup](Agent%20Costs%20Setup).

---

## Administration

Everything in this area needs the **Administration** permission (the `Portal.Administration` app role); without it the area isn't offered at all. See [Portal permissions](Portal%20Permissions).

### Monitoring

#### Service health
The at-a-glance green board, and the first place to look when something seems wrong. It has its own sub-sections, each loading on demand and auto-refreshing while open:

| Sub-section | What it tells you |
| --- | --- |
| **Overview** | Overall traffic light plus a per-section status grid. |
| **Import liveness** | When each web-job last completed a cycle, and per-section import times. |
| **Exceptions** | Exception volume over the last 24 hours and the most common exception types — a cheap early warning of failures no specific check anticipates. |
| **Component health** | Runtime credential, Service Bus and Application Insights connectivity. |
| **Data overview** | Record counts, recent volumes and data freshness, plus database size. |

This complements the Azure Monitor alert rules described in [Health alerts](Health%20Alerts): alerts *tell* you when something breaks, Service health is what you *look at*.

#### Install log
Every configuration that has been applied to the solution (the `sys_configs` table): when, by whom, the install messages, and the config JSON for each entry. The most recent entry is the current configuration — which makes this the fastest way to answer "what changed, and when?".

#### Profiling
The current state of the profiling data: earliest and latest dates for each compiled profiling table and for the source activity tables that feed it, plus a paged view of the profiling runbooks' own trace log. Use it to confirm the runbooks have actually run and to spot errors. See [Runbook schedules](Runbook%20Schedules), and [Rebuilding profiling data](Rebuilding%20Profiling%20Data) to recompile weeks.

### Manage

#### Teams permissions
Authorise (or de-authorise) individual teams for deep Teams analytics. The page lists your Teams through Microsoft Graph as you; when it has no Graph access for you yet, it offers **Connect to Microsoft Teams**, which asks Entra ID for the optional delegated permissions `Team.ReadBasic.All` and `ChannelMessage.Read.All`. Authorising a team stores your delegated refresh token for it in the `TeamsAuth` partition of the solution's `AnalyticsState` Azure table, for the importer to use. Teams that are not authorised here are not deeply analysed. See [Portal permissions → Teams deep analytics](Portal%20Permissions#teams-deep-analytics-delegated-graph-permissions).

#### Leadership group
Name the one Entra ID group (by object ID) whose direct members the Copilot Adoption Analyst view compares with the tenant. Off by default. The page reads the membership on demand and shows the last read's status, member and match counts, and any Graph error. The importer re-reads it every 6 hours. It needs the solution's storage account. See [Leadership comparison](Copilot%20Adoption%20Leadership%20Comparison).

#### User data lookup
Enter a user's UPN to see **everything the solution holds about that person** in SQL: their profile, per-category record counts broken down by workload, a drill-down to the most recent rows, and which import workloads are enabled (so a legitimate zero count is explained rather than mysterious). Because it is about one person, it needs **See PII** as well as Administration.

This is the page to use for a data-subject access request, or to answer "why is this person missing from a report?".

#### Service configuration
What this deployment is actually pointed at, in one place:

- **Azure resources** — SQL server, Redis, Cognitive Services, Service Bus and the web app URL.
- **Imports and schema** — which import workloads are enabled, and whether the database schema matches the deployed build. If migrations are pending it says so and names them; run the upgrader (see [Updating the solution](Updating%20the%20solution)).
- **Teams calls** — whether the calls import is on, the Graph call-records webhook endpoint, and the state of its subscription. There is a **test webhook** action that sends a live validation POST, which is the quickest way to prove the endpoint is reachable from Microsoft Graph.

Connection strings are never shown — only the resolved host names.

---

## Notes

- The portal is a single-page app, so its addresses look like `https://<your-web-app>/#/insights/overview`. These are safe to bookmark and to share with colleagues.
- **Addresses changed when the portal was split into two areas.** Older links such as `#/health` or `#/reports` are no longer recognised and land you on the Insights overview instead of erroring. Update any saved bookmarks or runbooks to the new addresses above.
