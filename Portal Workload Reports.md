[Web Portal](Web%20Portal) → **Workload reports**

Use this guide to choose the right Insights page for a question, then check that its evidence is available before exporting or making a decision. The portal groups its pages by workload: **Copilot**, **Agents**, **Apps & licences**, **SharePoint & OneDrive** and **Teams**; the same underlying page can be reached from a workload or a direct route.

Screenshots elsewhere in these guides use synthetic data. They illustrate controls and layouts, not import completion, consent or external-service acceptance.

## Choose the page and source

| Question | Released route | Source or next guide |
|---|---|---|
| How much evidence has arrived? | `/insights/overview` | Counts/newest timestamps; investigate [Service health](Web%20Portal#service-health) separately |
| Which reports are available? | `/insights/reports` | Report landing page; each workload requires its own enabled import |
| How is Copilot used? | `/insights/reports/copilot` | Audit-based [Copilot reports](Copilot%20Reports%20and%20Prompt%20History), not billing |
| What derived prompt statistics/categories exist? | `/insights/reports/copilot-prompts` | History can make this reachable without audit; [Prompt Categories](Prompt%20Categories) still requires separate opt-in |
| Which agents ran? | `/insights/reports/copilot-agents` | Audit agent evidence, counted turns and maker-testing exclusions; [Copilot Agent Evidence](Copilot%20Agent%20Evidence) |
| What do workload usage reports say? | `/insights/reports/usage` | Imported Microsoft 365 usage reports, `GraphUsageReports` |
| Which Office apps/platforms are used? | `/insights/reports/office-apps` | Imported usage reports; not per-user Teams app-install tracking, which was removed |
| What file activity was audited? | `/insights/reports/spo-audit` | SharePoint audit import (`ActivityLog`), not browser page views |
| What web traffic was tracked? | `/insights/reports/web-traffic` | AITracker and AppInsightsImporter; use Web activity for exploration |
| What call records or sent-email evidence exists? | `/insights/reports/calls`, `/insights/reports/emails` | Independent `Calls` and `SentEmails` opt-ins, permissions and privacy policies |
| Where should Copilot seats/enablement go? | `/insights/copilot-adoption` | [Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) |
| What does Copilot cost, and what does the evidence of use support? | `/insights/copilot-investment` (since Stable 1857) | [Copilot investment](Copilot%20Investment); modelled money from [saved assumptions](Copilot%20Investment%20Assumptions), never an invoice or a measured saving |
| Who consumed Copilot credits, from which source? | `/insights/copilot-spend` (since Stable 1857) | [Copilot spend](Copilot%20Spend); billed Copilot Studio credits and preview consumed-credit readings, kept apart, with no prices or assumptions |
| Which licence holders have observed activity? | `/insights/licence-activity` | [Licence Activity](Licence%20Activity); its dates select activity, not historical seat membership |
| How has weekly activity changed, and in which departments? | `/insights/activity-analysis` | [Activity analysis](Activity%20Analysis); weeks compiled by the profiling runbooks, not a live query |
| What was billed? | `/insights/agent-costs` | [Agent Costs](Agent%20Costs); delegated consumption and optional resource-scoped Azure costs |
| Which policies/signals accompanied Copilot use? | `/insights/dlp` | [Copilot DLP and Governance](Copilot%20DLP%20and%20Governance); embedded and tenant-wide feeds stay separate |

Copilot investment and Copilot spend were added in [Stable 1857](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1857) ([PR #787](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/787)).

Standard report routes accept the page's **1, 3 or 6 month** selection (`?months=1`, `3` or `6`). That selector is not the same as Copilot Adoption's rolling/past range, an explorer's day window, or Activity analysis's compiled weeks. Record the actual dates/source and filter, not just “last quarter”.

## Explore Teams

Open **Teams explorer** (`/insights/teams`).

1. Read the source-availability panel. Teams metadata, usage reports, meetings/calls and deep conversation analysis are separate inputs. A configured permission is not proof of a completed import.
2. Choose **7, 28, 90, 180 or 365 days**. Start with **Overview**, then use **Adoption**, **Meetings**, **Collaboration**, **Conversations** or **People** for the question at hand. Adoption can group by organisational dimensions such as department.
3. Keep the source/coverage explanation beside the result. A day with no imported call records does not prove no meetings occurred; a Team without delegated deep-analytics authorisation cannot supply channel-message evidence.
4. Use **People** only when authorised with See PII. Aggregate access does not authorise named lists or person-level exports.
5. Export the intended section/window and retain its method notes. Changing a period while a panel loads is not an additional independent observation.

For missing conversations, check [Teams permissions](Portal%20Administration#teams-permissions), delegated consent and the enabled imports before changing SQL or clearing checkpoints. See [Teams and calls troubleshooting](Teams%20and%20Calls%20Troubleshooting).

## Explore SharePoint web activity

Open **Web activity** (`/insights/web-activity`). This explores **browser tracking**, not the SharePoint audit feed.

1. Confirm the intended sites have AITracker activated, the tracker can reach Application Insights, and AppInsightsImporter has completed. Use [web tracking setup](Manual%20Install%20Web%20Tracking%20and%20Config) and [Verify](Verify).
2. Select **7, 28, 90, 180 or 365 days** and read **Overview** before drilling into **Visits**, **Pages**, **Journeys**, **Geography**, **Search** or **Technology**.
3. Treat page views, sessions and tracked time as their own measurements. They are not file edits, proof that content was read, or an employee-performance measure. AITracker's previous-page time updates and metadata caching have [documented boundaries](Product%20Notes).
4. Keep browser/network/cookie/privacy restrictions in mind when comparing cohorts. Missing client telemetry is not equivalent to no SharePoint use.
5. Export only the permitted scope. Check the administrator's global filter and local period before sharing a chart or workbook.

If the audit report is populated but web activity is empty, diagnose the tracker/Application Insights path rather than adding audit API permissions. Conversely, page tracking does not fill the audit report.

## Analyse weekly activity

Open **Activity analysis** (`/insights/activity-analysis`) for the compiled week-by-week view. The full guide, including definitions and who sees what, is [Activity analysis](Activity%20Analysis).

1. Wait for the availability check. Available metrics come from the compiled profiling data, not a fresh query to Microsoft services.
2. Choose the period and metrics. Filters - people, licences and activity ranges - need **See PII**; without it, the page covers everyone with recorded activity in the period. A printout records the period, metrics and filters with the figures.
3. If no metrics or weeks are available, an administrator should inspect **Administration → Profiling** and the [runbook schedules](Runbook%20Schedules). A report reader should request that check rather than rebuilding data.
4. A repaired audit record or updated SQL procedure does not rewrite already compiled weeks. Use [Rebuilding Profiling Data](Rebuilding%20Profiling%20Data) only as an approved maintenance operation, then refresh the report.
5. Match periods, definitions, filters and retention before comparing its figures with other reports. Physical audit rows, counted Copilot turns and compiled weekly measures need not be numerically identical.

## Permission and interpretation checks

The administrator's [Report Filter](Report%20Filter) is server-enforced across Insights, on top of the reader's choices. Only **Administration plus See PII** may edit/bypass it; neither bypass nor See PII overrides small-group suppression. A source error, suppressed cohort, unknown evidence and genuine zero are different results.

Before using a report in a decision, confirm:

- the intended import is enabled and has completed, with the required consent;
- dates and scope match the question, including publication delays and retained history;
- warnings, caps, incomplete results and missing sources are disclosed;
- the export matches the current view and is handled as organisational/personal data where applicable;
- no causal, productivity, security-effectiveness or billing claim is inferred from a usage chart alone.

The adoption-specific Power BI version is deprecated in favour of the Copilot Adoption portal (#261). This decision does **not** deprecate these workload pages or unrelated [Activity & Usage Analytics PBIT reports](Analytics).

[Return to Web Portal](Web%20Portal) · [Administration tasks](Portal%20Administration)
