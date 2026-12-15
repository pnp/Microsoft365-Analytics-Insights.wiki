<a id="guide-topics"></a>
**In this section:** [Portal Administration](Portal%20Administration) · [User Scope and Purge](User%20Scope%20and%20Purge) · [Portal Workload Reports](Portal%20Workload%20Reports)

The solution ships a web portal — the ASP.NET **Web** app service — that everyone signs in to with Entra ID (Azure AD). It serves two very different audiences, so it is split into two areas that you switch between in the header:

| Area | Who it's for | What it answers |
| --- | --- | --- |
| **Insights** | Adoption / business owners, report consumers | *What is the data telling us?* |
| **Administration** | IT operators, whoever installed the solution | *Is the service running, and what is it pointed at?* |

The portal opens on **Insights**. Each area has its own left-hand navigation; switching areas keeps you signed in and does not reload the page.

> **Who can see what?** Sign-in gives access to aggregate Insights. **Administration**, **See PII** (named reports and exports) and **Conversation Content** (retained Copilot messages) are independent permissions. [Create and assign portal roles in Entra (screenshots)](Portal%20Permissions) · [Check someone's access](Portal%20Permission%20Verification) · [Restrict sign-in](Portal%20Permission%20Verification#restrict-who-can-sign-in)

---

## Insights

**The administrator's report filter.** A portal administrator can narrow Insights reports on top of any filter a reader adds, for example so that each manager sees only their own organisation. Reports show these conditions near the top, labelled **Set by your administrator**. The [report filter](Report%20Filter) doesn't limit Copilot conversation searches.

### Overview
The landing page. How much of each workload is in the database (audit events, web hits, Copilot interactions, users, and so on) and how fresh it is — the newest audit event and the newest web hit.

Use it as a quick "is data still arriving?" check. If the counts look wrong or the newest event is old, go to **Administration → Service health** for the reason.

Since Stable 1856 ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)), most counts are read from SQL's own row-count metadata, the same source as **Service health → Data overview**, instead of counting every row of the largest tables, so they can differ slightly from an exact count. A tile whose count couldn't be read in time shows `-` rather than `0`, which would look like an import that had stopped; reload a minute later. After upgrading to 1856, the users count can also drop, because that release deletes the placeholder users that earlier builds created from concealed usage reports ([why](Usage%20Reports%20and%20Email%20Troubleshooting#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading)).

### Reports
An in-app version of the Power BI reports, with a sub-area per workload. Workload charts appear when their import is **enabled** — confirm which imports are on under **Administration → Service configuration**.

The released navigation groups **Copilot, Agents, Apps, SharePoint and Teams**. For the complete route/source map, Teams explorer, Web activity and weekly Activity analysis procedures, see [Portal Workload Reports](Portal%20Workload%20Reports).

Each area charts usage over a configurable window (the last 3 months by default).

**Prompt-category reports in 1852:** enabling the interaction-history import makes **Reports → Copilot** reachable even with the audit import off; history-only mode does not fetch the audit or agent-chart reports. Category mix/trend still needs the separate durable categorisation opt-in and an immutable taxonomy; opening the tab grants no processing consent. Reported groups need **ten distinct people** and are aggregate-only. See [Prompt categories](Prompt%20Categories), including caps, refusals and coverage limits.

### Copilot Adoption
Answers the two questions that decide Copilot spend:

- which **licensed** users are not getting value from their licence (as a graded score, not a yes/no); and
- which **unlicensed** heavy Microsoft 365 users have the strongest case for one.

Both lists export to CSV so they can be handed to department leads or attached to a licence request. The lists and their exports show individual people, and the page-wide user filter can narrow the figures to a handful of them, so all of these need **See PII**; without it the page shows the aggregate figures only.

For a walkthrough of the page and how to run a licence review with it, see the [Copilot Adoption user guide](Copilot%20Adoption%20User%20Guide).

**Available in 1852:** if an administrator names a leadership group, the **Analyst view** compares its adoption with the tenant's, using current direct membership. It shows totals only and suppresses both a small leader cohort **and a small outside-group complement**, even for See PII holders. It is available only for the whole-tenant report. See [Leadership comparison](Copilot%20Adoption%20Leadership%20Comparison).

### Copilot investment
**Since Stable 1857** ([PR #787](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/787)). Asks what Copilot costs here and what the evidence of use supports. It sets the licence run rate and billed Copilot Studio credits beside each licensed person's observed use, then models a return from your organisation's own assumptions: a licence price, an hourly cost, and the minutes Copilot gives back on a day someone uses it. The money is modelled, never an invoice or a measured saving, and it stays hidden until an administrator saves those assumptions or a reader tries their own with **What-if**. Aggregates are open to every signed-in reader; the **People** tab, the user filter and grouping by manager need **See PII**. See [Copilot investment](Copilot%20Investment). Administrators set the figures on [Copilot Investment Assumptions](Copilot%20Investment%20Assumptions).

### Copilot spend
**Since Stable 1857** ([PR #787](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/787)). Who consumed Copilot credits, when, from which source and where in the organisation, as the billing sources state it: **no prices, no value and no recommendations**. It lays billed Copilot Studio credits (a daily ledger) beside the preview consumed-credit readings and never adds them together. Anything that names a person needs **See PII**. If a billing connection needs attention, a warning banner says so, here and on Copilot investment. See [Copilot spend](Copilot%20Spend).

### Copilot conversations

Open **Insights → Copilot → Copilot conversations** to check what prompts, responses or summaries this deployment keeps. This page needs [`Portal.ConversationContent`](Portal%20Permissions#copilot-conversations) (since Stable 1867), not Administration. **See PII** is also needed for sign-in names and searching by person. Reads are audited.

### Licence activity
Always visible, including when its user-metadata prerequisite is disabled. It compares every licence side by side — people assigned, an **adoption score** and each service's active share, sortable on any column, with licences nobody holds hidden by default — against **everyone holding a licence**. Selecting a licence shows its services in place, read against everyone or any other licence. The **People** tab — the most and least active people across every licence or for one licence, with UPN/email search and bounded paging — is for readers with **See PII**, and **By department & country** shows the same activity by department and country. Its own date controls support presets and a validated custom UTC range. **Export to Excel** saves the current bounded snapshot with coverage and interpretation notes. See [Licence activity](Licence%20Activity) for prerequisites and important data limitations.

### Activity analysis
The portal's version of the Power BI **Analytics** report page. It charts the weekly usage metrics the profiling runbooks compile (Teams, Outlook, OneDrive, SharePoint, Copilot and Viva Engage) over time — the last 12 months by default — with active people by company and department, and a department-by-metric table of totals (**Sum**) and the people who did each thing (**Unique**). Readers with **See PII** can also filter by people, licence and each person's activity, expand a department to its people, and see the top people. It needs the profiling runbooks to have run; see [Activity analysis](Activity%20Analysis).

### DLP impact

Where Microsoft Purview Data Loss Prevention policies stopped Microsoft 365 Copilot using content — which **agents** and which **people** were affected, how often, and which policies were responsible. Agent and person rows expand to show the individual policies behind their numbers; the person rows need **See PII**.

Blocked and **audited-only** are always separate columns, because a policy still in simulation matches without withholding anything; merging them would report users as blocked when they were not.

**This needs no extra API permission** — it reads the Copilot audit records the `Copilot` import already collects, which are the only place a DLP block can be attributed to a specific agent. A second, **optional** section shows tenant-wide DLP activity (Exchange, SharePoint/OneDrive, endpoints) and needs the `ImportDlp` toggle plus `ActivityFeed.ReadDlp` consent; it is kept separate because those records carry no agent identity.

**Available in 1852:** a separate **Copilot governance signals** section reports jailbreak/XPIA **per 10,000 interactions where the relevant signal was reported**, with coverage/numerator/denominator. Missing signals are not clean/zero. It also shows labelled-resource share, model/plugin mix and agents blocked by DLP, with links to the agent verdicts. See [governance definitions](Copilot%20DLP%20and%20Governance#copilot-governance-signals).

See [Copilot → DLP impact on Copilot](Copilot%20DLP%20and%20Governance#dlp-impact-on-copilot).

### Agent costs
What Microsoft billed for your Copilot Studio agents (Copilot Credits) by agent, environment and billing feature, plus optional Azure spend. It is empty until the opt-in **Copilot Studio credits** and/or **Azure costs** imports are enabled and granted permissions — see [Agent costs setup](Agent%20Costs%20Setup).

Stable 1852 requires a **shared delegated billing-administrator connection** for consumption; capacity remains app-only. **Connection required**, **reconnect needed**, a failure and a measured zero are different states. These credits/capacity do not establish Cowork funding.

---

## Administration

Everything in this area needs the **Administration** permission (the `Portal.Administration` app role); without it the area isn't offered at all. See [Portal permissions](Portal%20Permissions).

The [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection) connection, added in Stable 1856, uses that same Administration permission ([PR #784](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/784)); there is no separate connection-operator role. Its panel explains the required source permissions before you connect.

### Monitoring

#### Service health
The at-a-glance green board, and the first place to look when something seems wrong. It has its own sub-sections, each loading on demand and auto-refreshing while open:

| Sub-section | What it tells you |
| --- | --- |
| **Overview** | Overall traffic light plus a per-section status grid. |
| **Import liveness** | When each web-job last completed a cycle, and per-section import times. |
| **Exceptions** | Exception volume over the last 24 hours and the most common exception types — a cheap early warning of failures no specific check anticipates. |
| **Component health** | Runtime credential, Service Bus and Application Insights connectivity, plus components that report their own health, such as the [Copilot audit backfill](Copilot%20Backfill%20Recovery#when-a-backfill-finishes). |
| **Data overview** | Record counts, recent volumes and data freshness, plus database size. |

This complements the Azure Monitor alert rules described in [Health alerts](Health%20Alerts): alerts *tell* you when something breaks, Service health is what you *look at*.

Since Stable 1856 ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)), a sub-section that depends on Application Insights or Service Bus (**Import liveness**, **Exceptions**, **Component health**) gives up after 40 seconds and says so, for example *Couldn't load import liveness: Timed out after 40 seconds.*, instead of holding up the page; it's tried again 20 seconds later. A **Component health** check that ran out of time counts as failed, never as passing. **Data overview** reads its record counts and database size from SQL catalog views that any identity allowed to read the tables can see, so they no longer go missing where the web app's database identity lacks the `VIEW DATABASE STATE` permission (`VIEW DATABASE PERFORMANCE STATE` on Azure SQL), as on Entra-only Azure SQL deployments, where the web app signs in as its managed identity. Requests for pages that don't exist (`404`s, for example from internet scanners probing the site) are no longer recorded as exceptions, so the **Exceptions** count can drop after upgrading.

While [message tracing](Message%20Tracing#message-tracing) is switched on, Component health shows a **Message tracing** row as Degraded, and so does the overall status. That's a deliberate reminder that API responses are being saved, not a fault. The row is also Degraded if tracing was requested but can't run, or can't save to Azure Blob storage; when tracing is off there's no row.

#### Install log
Every configuration that has been applied to the solution (the `sys_configs` table): when, by whom, the install messages, and the config JSON for each entry. The most recent entry is the current configuration — which makes this the fastest way to answer "what changed, and when?".

> **Since Stable 1859** ([PR #814](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/814)): the installer records the configuration without its secrets, and the Install log leaves out any property or value that carries a secret, including in older entries; an entry that isn't JSON shows `—`. The first install that registers its configuration with 1859 also removes the secrets from the older rows in `sys_configs`. Builds before 1859 record the configuration with its encrypted secrets (the SQL administrator password and the app secrets, encrypted under the configuration file's password), and their Install log shows them. If people you don't trust with those secrets held **Administration** or could read `sys_configs`, consider rotating them after upgrading: 1859 stops the exposure, but can't undo it. See [Security model → After upgrading from a build before 1859](Security%20Model#after-upgrading-from-a-build-before-1859).

#### Profiling
The current state of the profiling data: earliest and latest dates for each compiled profiling table and for the source activity tables that feed it, plus a paged view of the profiling runbooks' own trace log. Use it to confirm the runbooks have actually run and to spot errors. See [Runbook schedules](Runbook%20Schedules), and [Rebuilding profiling data](Rebuilding%20Profiling%20Data) to recompile weeks.

## Notes

- The language menu supports English and Spanish. UI/help and built-in guidance titles are translated; imported directory/package names and administrator-authored taxonomies remain as entered. Exports can retain English methodology/guidance labels.
- The portal is a single-page app, so its addresses look like `https://<your-web-app>/#/insights/overview`. These are safe to bookmark and to share with colleagues.
- **Addresses changed when the portal was split into two areas.** Older links such as `#/health` or `#/reports` are no longer recognised and land you on the Insights overview instead of erroring. Update any saved bookmarks or runbooks to the new addresses above.
