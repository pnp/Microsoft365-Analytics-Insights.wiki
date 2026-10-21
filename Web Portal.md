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

**The administrator's report filter.** A portal administrator can set a filter that every Insights page applies for everyone, on top of any filter a reader adds; for example, so that each manager sees only their own organisation. When one is set, every page shows its conditions near the top, labelled **Set by your administrator**, and readers can't remove them. See [Report filter](Report%20Filter).

### Overview
The landing page. How much of each workload is in the database (audit events, web hits, Copilot interactions, users, and so on) and how fresh it is — the newest audit event and the newest web hit.

Use it as a quick "is data still arriving?" check. If the counts look wrong or the newest event is old, go to **Administration → Service health** for the reason.

### Reports
An in-app version of the Power BI reports, with a sub-area per workload. Workload charts appear when their import is **enabled** — confirm which imports are on under **Administration → Service configuration**.

Each area charts usage over a configurable window (the last 3 months by default).

**Prompt-category reports in 1852:** enabling the interaction-history import makes **Reports → Copilot** reachable even with the audit import off; history-only mode does not fetch the audit or agent-chart reports. Category mix/trend still needs the separate durable categorisation opt-in and an immutable taxonomy; opening the tab grants no processing consent. Reported groups need **ten distinct people** and are aggregate-only. See [Prompt categories](Prompt%20Categories), including caps, refusals and coverage limits.

### Copilot Adoption
Answers the two questions that decide Copilot spend:

- which **licensed** users are not getting value from their licence (as a graded score, not a yes/no); and
- which **unlicensed** heavy Microsoft 365 users have the strongest case for one.

Both lists export to CSV so they can be handed to department leads or attached to a licence request. The lists and their exports show individual people, and the page-wide user filter can narrow the figures to a handful of them, so all of these need **See PII**; without it the page shows the aggregate figures only.

For a walkthrough of the page and how to run a licence review with it, see the [Copilot Adoption user guide](Copilot%20Adoption%20User%20Guide).

**Available in 1852:** if an administrator names a leadership group, the **Analyst view** compares its adoption with the tenant's, using current direct membership. It shows totals only and suppresses both a small leader cohort **and a small outside-group complement**, even for See PII holders. It is available only for the whole-tenant report. See [Leadership comparison](Copilot%20Adoption%20Leadership%20Comparison).

### Licence activity
Always visible, including when its user-metadata prerequisite is disabled. It provides an executive SKU overview, separate workload activity distributions and department/country breakdowns, plus a **People** tab — ranking, UPN/email search and bounded paging — for readers with **See PII**. Its own date controls support presets and a validated custom UTC range. **Export to Excel** saves the current bounded snapshot with coverage and interpretation notes. See [Licence activity](Licence%20Activity) for prerequisites and important data limitations.

### DLP impact

Where Microsoft Purview Data Loss Prevention policies stopped Microsoft 365 Copilot using content — which **agents** and which **people** were affected, how often, and which policies were responsible. Agent and person rows expand to show the individual policies behind their numbers; the person rows need **See PII**.

Blocked and **audited-only** are always separate columns, because a policy still in simulation matches without withholding anything; merging them would report users as blocked when they were not.

**This needs no extra API permission** — it reads the Copilot audit records the `Copilot` import already collects, which are the only place a DLP block can be attributed to a specific agent. A second, **optional** section shows tenant-wide DLP activity (Exchange, SharePoint/OneDrive, endpoints) and needs the `ImportDlp` toggle plus `ActivityFeed.ReadDlp` consent; it is kept separate because those records carry no agent identity.

**Available in 1852:** a separate **Copilot governance signals** section reports jailbreak/XPIA **per 10,000 interactions where the relevant signal was reported**, with coverage/numerator/denominator. Missing signals are not clean/zero. It also shows labelled-resource share, model/plugin mix and agents blocked by DLP, with links to the agent verdicts. See [governance definitions](Copilot#copilot-governance-signals).

See [Copilot → DLP impact on Copilot](Copilot#dlp-impact-on-copilot).

### Agent costs
What Microsoft billed for your Copilot Studio agents (Copilot Credits) by agent, environment and billing feature, plus optional Azure spend. It is empty until the opt-in **Copilot Studio credits** and/or **Azure costs** imports are enabled and granted permissions — see [Agent costs setup](Agent%20Costs%20Setup).

Stable 1852 requires a **shared delegated billing-administrator connection** for consumption; capacity remains app-only. **Connection required**, **reconnect needed**, a failure and a measured zero are different states. These credits/capacity do not establish Cowork funding.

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
| **Component health** | Runtime credential, Service Bus and Application Insights connectivity, plus components that report their own health, such as the [Copilot audit backfill](Copilot#when-a-backfill-finishes). |
| **Data overview** | Record counts, recent volumes and data freshness, plus database size. |

This complements the Azure Monitor alert rules described in [Health alerts](Health%20Alerts): alerts *tell* you when something breaks, Service health is what you *look at*.

While [message tracing](Troubleshooting#message-tracing) is switched on, Component health shows a **Message tracing** row as Degraded, and so does the overall status. That's a deliberate reminder that API responses are being saved, not a fault. The row is also Degraded if tracing was requested but can't run, or can't save to Azure Blob storage; when tracing is off there's no row.

#### Install log
Every configuration that has been applied to the solution (the `sys_configs` table): when, by whom, the install messages, and the config JSON for each entry. The most recent entry is the current configuration — which makes this the fastest way to answer "what changed, and when?".

#### Profiling
The current state of the profiling data: earliest and latest dates for each compiled profiling table and for the source activity tables that feed it, plus a paged view of the profiling runbooks' own trace log. Use it to confirm the runbooks have actually run and to spot errors. See [Runbook schedules](Runbook%20Schedules), and [Rebuilding profiling data](Rebuilding%20Profiling%20Data) to recompile weeks.

### Manage

#### Teams permissions
Authorise (or de-authorise) individual teams for deep Teams analytics. The page lists your Teams through Microsoft Graph as you; when it has no Graph access for you yet, it offers **Connect to Microsoft Teams**, which asks Entra ID for the optional delegated permissions `Team.ReadBasic.All` and `ChannelMessage.Read.All`. Authorising a team stores your delegated refresh token for it in the `TeamsAuth` partition of the solution's `AnalyticsState` Azure table, for the importer to use. Teams that are not authorised here are not deeply analysed. See [Portal permissions → Teams deep analytics](Portal%20Permissions#teams-deep-analytics-delegated-graph-permissions).

#### Leadership group
**Available in 1852; off by default.** Name the Entra group whose direct members the Analyst view compares with the tenant. Saving or requesting a read queues a **durable importer request**; the admin HTTP request does not query Graph membership or SQL. **Check status** reads the cached outcome. The importer refreshes after 6 hours on success or 1 hour after failure, with a 10,000-member cap. Storage/Table access is required. See [Leadership comparison](Copilot%20Adoption%20Leadership%20Comparison).

#### Copilot Studio billing connection

**Available in 1852.** Connect/reconnect the same authorised account used to sign in, or disconnect the deployment's shared consumption connection. Exact Web callback, delegated Power Platform consent and durable Storage/Table access are required; no app-only consumption fallback is attempted. Credentials are encrypted and are not returned by the status API. See [setup and symptoms](Agent%20Costs%20Setup#consumption-connect-the-billing-administrator).

#### Prompt categories

**Available in 1852; off by default.** Review processing governance, choose an administrator taxonomy and per-cycle cap, then explicitly save durable opt-in. Provisioning an OpenAI service alone does not enable it. Saved versions remain immutable; the model does not infer Directing/Supervising metadata. Review run counters and failures, and pause the importer for immediate halt. See [Prompt categories](Prompt%20Categories).

#### Agent 365 catalogue

**Available in 1852; optional and off.** Read documented package metadata and aggregate usage from the latest completed licensed/consented catalog import; failed/incomplete runs preserve the previous completed snapshot. Explicit null last-use is Never used; absent metrics are Usage not reported. This requires Administration, not See PII, and is not a billing/owner report.

#### User data lookup
Enter a user's UPN to see **everything the solution holds about that person** in SQL: their profile, per-category record counts broken down by workload, a drill-down to the most recent rows, and which import workloads are enabled (so a legitimate zero count is explained rather than mysterious). Because it is about one person, it needs **See PII** as well as Administration.

This is the page to use for a data-subject access request, or to answer "why is this person missing from a report?".

**Licence and data diagnostics** (unreleased). Below the profile, the page explains why the person shows as licensed or unlicensed: their stored licences and the Copilot seat rule behind each, a live comparison with Microsoft Graph, the reporting rule re-run for them alone, and how fresh each kind of data about them is. **Refresh this person from the directory** asks the importer to correct the database for that one person. **Troubleshoot this person** on Copilot Adoption's person lists opens the page with the report's settings. See [User licence diagnostics](User%20Licence%20Diagnostics).

#### User organisations
Your own ways of grouping people that Entra ID doesn't track reliably, such as a cost centre, a business unit or a team from an HR export. Each organisation type takes its values either from a custom Microsoft Entra attribute, read on every user import, or from a CSV file you upload on the page, and a person has at most one value per type. The types can then be filtered on, like any Entra ID attribute, in the user filter and the [report filter](Report%20Filter). Changing which Entra attributes are in use makes the next import cycle read every user once, so that cycle takes longer than usual.

#### User import
Whether the Graph **user import** has a stored checkpoint, and a way to clear it.

After its first full read, the user import saves a checkpoint, a Microsoft Graph `/users/delta` token, so each later run reads only the users that changed. It is kept in the `UserImport` partition of the solution's `AnalyticsState` Azure table. The page shows:

- whether the user import is switched on (`GraphUsersMetadata`);
- where the checkpoint is kept, whether one is stored, and its partition and row key (the token itself is never shown);
- when the user import last completed, and how often it runs (`GraphMetadataImportIntervalHours`).

**Clear checkpoint** makes the next run read **every** user again, exactly as a first install does. Use it when user details in the reports look out of date, or after the user import has been switched off or failing for weeks. Nothing is deleted from the database, but on a large tenant the full read takes much longer than a normal run. By default the import then runs on the next import cycle; untick **Run the user import on the next import cycle** to let it wait for its normal interval instead.

It is safe to clear the checkpoint while a user import is running: that run does not save its checkpoint over yours, so the full read still happens on the next cycle.

Without Azure Storage (no `Storage` connection string) there is nothing to clear: the checkpoint is never saved, and every run already reads every user.

#### User scope
How `UserGroupsFilter` resolved, and a purge of what was imported about people outside it. The filter itself, and what it does to each import, is described in [Configuration reference → Restricting imports to Entra groups](Configuration%20Reference#restricting-imports-to-entra-groups-usergroupsfilter).

- **Filter** — the configured patterns, whether they resolved and when, and how many people are in scope. If the groups couldn't be read it says why; a `403` from Microsoft Graph means the runtime app registration is missing `Group.Read.All`. **Refresh** reads the groups again straight away; otherwise the web app re-reads them about once an hour.
- **Groups** — each matched group with its object ID, how many direct user members it has, and which patterns matched it. Patterns that matched no group are listed too.
- **People in the database** — how many users are stored, and how many of them are inside and outside the scope.

##### Purging people outside the scope
The filter only affects what is imported from now on. **Purge** removes what was imported earlier about everyone outside the scope: people imported before the filter was set, and people who have since left its groups.

| | |
|---|---|
| **Deleted** | Their audit-log events and Copilot details; web sessions, page views, clicks and searches; page comments and likes; sent-email records; Teams ownership, membership and reactions; Microsoft 365, Copilot and Cowork usage rows; Copilot interaction-history statistics; licence assignments and licence history, Copilot Studio per-user credits and Copilot reclaim exclusions; their user-organisation values; and then their user record. |
| **Anonymised** | On a Teams call with someone inside the scope, they become the anonymous **Unknown User** and their call feedback is deleted. A call with nobody inside the scope left on it is deleted. A Power App or flow they were given access to keeps its share record, without them as the recipient. People they managed are kept, with no manager, and replies to their page comments are kept, no longer linked to the comment. |
| **Kept** | Everything about people inside the scope, and tenant-wide figures such as the Copilot summaries and SharePoint site usage. The shared lists the imports look values up in - email addresses, page URLs and search terms - are not purged, so an address can remain as a recipient of email sent by someone inside the scope. Nor is the change log of user-organisation CSV imports, kept in Azure Storage, which records whom each import changed: it is a record of administrators' actions. |

**It can't be undone.** If you might need the data again, take a database backup first, or note the time you start so that Azure SQL point-in-time restore can take you back.

**When it won't start.** A purge only ever works from a list of group members read from Microsoft Graph at that moment - complete, and with at least one person in it. It won't start:
- when no filter is set, because everyone is in scope;
- when the groups can't be read completely. The last list that did resolve is never used, because someone who has joined a group since would look as if they were outside it;
- when the filter matches nobody, because that would remove everyone;
- when there is nobody outside the scope, or another purge is already running.

You also have to tick a box confirming that you understand it can't be undone.

**While it runs.** The purge works in the background, in small batches, while the imports carry on, so you can leave the page. When you come back it shows the phase, how many people it has removed, and how many rows it has changed per table: a table name counts rows deleted, and a `table.column` name counts rows kept but anonymised. Only one purge runs at a time, even when the web app has several instances, and every instance shows its progress.

- **Stop** takes effect after the current batch. What has been removed stays removed; start the purge again to finish it.
- **If the web app restarts** - a deployment, a scale operation, platform maintenance - the purge starts again by itself when the web app does, and finishes. It works out afresh who is outside the scope and removes whatever is still stored about them, so nothing is missed. This needs Azure Storage: without it, a restart stops the purge instead (see *Where it keeps its progress* below).
- **Changing `UserGroupsFilter`** restarts the web app, and a running purge then stops instead of carrying on: the people it was removing were chosen under the old filter, so some may be inside the new one. Start it again to purge against the new filter. If the filter changes after you confirm a purge but before it has worked out who to remove, it removes nobody.
- **If Azure Storage can't be reached,** the page still shows the scope and the counts, but a purge can't start, because it couldn't record its progress. A purge that loses it part-way stops and says so; what it removed stays removed, and starting it again finishes the job.
- **People with new data.** The imports keep running during a purge. They re-read the groups about once an hour, so for up to an hour they can still import data about someone who has just left a group - and if they haven't been able to read the groups since they started, they import everyone. Anyone outside the scope who gets new data after the purge has passed a table is kept, together with that data, and counted as **skipped**. Running the purge again removes them.

**How long it takes.** Mostly it depends on how many rows it deletes. On a developer machine, with 200,000 users and 2 million audit events, a purge of 20% of the people took about a minute, and a purge of 90% of them (a filter set to a pilot group) about ten minutes. It reads each per-person table once, a batch at a time, so the time grows in step with the size of the database. It also writes transaction log for every row it deletes - around half a kilobyte on that test data, more where rows carry larger payloads. On a smaller Azure SQL service tier that log rate, not the CPU, sets the pace: a purge that removes tens of millions of rows can run for many hours there, and the imports slow down while it runs. Consider scaling the database up for the duration.

**Who can run it.** Anyone with the Administration permission (`Portal.Administration`); it doesn't need See PII. Each purge records who started it.

**Logs.** Each purge logs its progress to the web app's Application Insights as `traces`, and a failure as an `exception` too, with the purge's number and counts. It also records a `UserScopePurge` custom event when it starts and when it ends or stops, with who started it, the outcome and the counts - a record of every purge that lasts after the page has forgotten it. None of these name anyone the purge removed.

**Where it keeps its progress.** Nowhere in the analytics database, which holds reporting data only, so there is no database upgrade for this feature. While a purge runs, the list of people it is removing exists only in the purge's own database session, and the one-at-a-time rule is a lock held by that session; both disappear with it. The purge's record - progress, counts, who started it - is kept in the solution's runtime state table, `AnalyticsState`, in its Azure Storage account (partition `UserScopePurge`), where a finished purge's record stays for 90 days. A deployment with no Storage connection string keeps the record in the web app's memory instead, and the page says so: there a restart stops a running purge rather than resuming it, and with several web app instances only the one running the purge shows its progress.

#### Report filter
Conditions that every Insights report applies for everyone, on top of any filter a reader adds. A condition can compare with the person viewing, such as *Management chain includes the viewer*, so one filter gives each manager their own slice. The page previews your draft against your own account before you save. Because its value picker lists people, it needs **See PII** as well as Administration. See [Report filter](Report%20Filter).

#### Copilot audit backfill
**Preview.** A one-off import of Copilot interactions from up to 180 days ago that the normal audit import could never reach: after a new install, after switching the `Copilot` import on, or after an importer outage of more than about a week. Start a backfill here, follow it day by day, and cancel it if you need to. It works a few minutes at a time during the importer's cycles, and needs the optional Microsoft Graph permission `AuditLogsQuery.Read.All`, which the installer doesn't grant. Administration on its own is enough. See [Copilot → Backfilling older Copilot history](Copilot#backfilling-older-copilot-history-preview).
#### Copilot Adoption settings
**Available in 1852.** Change only the three engagement-score weights (default 50/30/20) and Developing / Established / Champion thresholds (25/50/75). See the last 50 changes or reset those six values. Administration is required; See PII is independent. Each next report request reads the setting, on every web server. Storage/Table access is required to save; an unreadable stored setting refuses the report instead of substituting defaults. See [Changing the score weights and adoption levels](Copilot%20Adoption%20User%20Guide#changing-the-score-weights-and-adoption-levels).

#### Service configuration
What this deployment is actually pointed at, in one place:

- **Azure resources** — SQL server, storage account, Cognitive Services, Service Bus and the web app URL.
- **Imports and schema** — which import workloads are enabled, and whether the database schema matches the deployed build. If migrations are pending it says so and names them; run the upgrader (see [Updating the solution](Updating%20the%20solution)).
- **Teams calls** — whether the calls import is on, the Graph call-records webhook endpoint, and the state of its subscription. There is a **test webhook** action that sends a live validation POST, which is the quickest way to prove the endpoint is reachable from Microsoft Graph.

Connection strings are never shown — only the resolved host names.

---

## Notes

- The language menu supports English and Spanish. UI/help and built-in guidance titles are translated; imported directory/package names and administrator-authored taxonomies remain as entered. Exports can retain English methodology/guidance labels.
- The portal is a single-page app, so its addresses look like `https://<your-web-app>/#/insights/overview`. These are safe to bookmark and to share with colleagues.
- **Addresses changed when the portal was split into two areas.** Older links such as `#/health` or `#/reports` are no longer recognised and land you on the Insights overview instead of erroring. Update any saved bookmarks or runbooks to the new addresses above.
