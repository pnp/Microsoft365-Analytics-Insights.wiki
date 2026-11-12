<a id="guide-topics"></a>
**In this section:** [Diagnostics](Licence%20Activity%20Diagnostics)

> **Availability:** in stable releases, where the page is labelled **Preview**. The [measured scale limitations](Licence%20Activity%20Diagnostics#measured-scale-limitations-azure-sql-200-400-dtus) on the diagnostics page still apply.

**Insights > Licence activity** is a high-level explorer for leaders reviewing Microsoft 365 usage and administrators reviewing licence assignments. It compares every licence side by side - how many people hold it, its adoption score, and how much its holders use Teams, Outlook, OneDrive, SharePoint and Copilot - against everyone holding a licence. It does not analyse content or prompts, buy licences, or remove assignments.

## What the figures mean

| Figure | Interpretation |
| --- | --- |
| Assigned users for a SKU | Distinct users currently present in that SKU's imported assignments. A person assigned two SKUs appears in both. |
| Distinct assigned users | Unique people across the selected demographic population. Do not substitute a sum of SKU assignments. |
| Everyone holding a licence | The same unique people as one population, whichever licences they hold: the "any licence" view of each service, and the baseline every licence is compared with. |
| Adoption score | 0-100, to one decimal place: the share of measured weeks in which a licence's holders were active, added up over every holder and every service that could be measured for them. 100 means every holder used every measured service in every week of the period; 0 means no recorded activity at all. A service that could not be measured for someone is left out of their score rather than counted as unused. A dash means nothing could be measured. The score ranks licences by use; it does not measure value or productivity. **Since Stable 1859** ([PR #820](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/820)): the score is the average of each person's active share per measured service, so every service counts equally whatever its unit. In builds before 1859, Copilot measured from Microsoft's 28-day report counts 28 days where every other service counts four weeks, so it outweighs each of them about seven to one. |
| Workload activity | Evidence of that licence holder's activity, not proof that this particular SKU enabled it. Overlapping licences make attribution impossible. |
| Purchased or available seats | Not reported. The existing assignment tables do not establish purchased capacity. |
| Historical period | Activity in the selected reporting period compared with **currently imported assignments**, not proven historical licence ownership. |

These are activity estimates, not productivity, ROI or compliance measures. Low activity is a reason to investigate with the user or department, not sufficient evidence to remove a licence.

> **Licence history is available in current stable.** The user import records observed holdings/counts from the first completed history refresh. Copilot Adoption uses it for past ranges; **Licence Activity still uses current licences**, with its dates selecting activity. See [Licence history](Database%20Schema#licence-history) and [one-person diagnostics](User%20Licence%20Diagnostics) before interpreting a discrepancy.

## Prerequisites and access

The tab stays visible even if imports are disabled. `GraphUsersMetadata` supplies licence-to-user assignments; when it is disabled, the page explains the prerequisite instead of displaying a misleading empty report. Enable **user metadata** in the installer and allow its import to complete.

Microsoft 365 workload measures use the existing `GraphUsageReports` import. Copilot prefers the official per-user `GraphCopilotUsageReports` source where it can answer the selected period, with supported imported evidence used as a fallback. Each workload identifies its source and coverage independently. A missing workload does not hide the feature.

Everyone who can sign in to the portal sees the licence overview, the workload distributions and the department and country breakdowns. The per-person view — the **People** tab, with its ranking, search and paging — and the people in the Excel export need the **See PII** permission, the `Portal.SeePII` app role, enforced from Stable build 1846. See [Portal permissions](Portal%20Permissions).

> **Since Stable 1859** ([PR #805](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/805)): readers without See PII lose the **Department** and **Country** filters, and the server refuses those narrowings with **403**. Their overview and export combine departments and countries of fewer than 5 people into one *smaller groups, combined* row. A licence held by one to four people keeps its holder count, but its activity levels and adoption score are hidden, and a view with only one to four licence holders in it shows no figures at all. Readers with See PII see everything as before.

> **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #883](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/883)): a licence held by 5 or more people is also hidden from readers without See PII when, set against *Everyone holding a licence* and the other licences, its figures would reveal the activity of one to four people. The page, the licence detail and the Excel export say why. See [Portal permissions → Small groups withheld from readers without See PII](Portal%20Permissions#small-groups-withheld-from-readers-without-see-pii).

An earlier pre-release build gated the drill-down behind a `LicenceActivity.ReadUsers` app role. Nothing reads that role any more: if you created it, delete it and its assignments, and assign `Portal.SeePII` instead.

No database migration or installer saved-config schema change is required.

## Explore the population

Above the report, choose the reporting window and, optionally, one **Department** and one **Country**; they scope every tab. An administrator's [report filter](Report%20Filter) narrows every figure too, as on the other Insights pages, and the export records it.

The notes about how to read the figures sit in one **About these figures** panel above the tabs. Hide it once you have read it and it stays hidden in that browser, collapsed to a button that still says how many notes there are.

The page has three tabs: **Licences**, **People** (shown only to readers with **See PII**) and **By department & country**.

### Licences

The tab opens with three headline figures: **People with a licence** (each person counted once), **Licences held** (plus how many licence types nobody holds, if any) and the **Adoption score** of everyone holding a licence. Below them, **Compare licences** puts every licence in one table: people assigned, adoption score and, for each service, its holders' activity levels and the share of measured holders who were active.

- **Sort by any column.** The table opens with the licences held by the most people first. Licence names sort A-Z first and every figure sorts highest first; a second click reverses the order. A licence whose score or service could not be measured always sorts last, whichever the direction.
- **Everyone holding a licence** leads the table as the baseline row.
- **Licences nobody holds are hidden by default.** Turn off the **Hide licences nobody holds** switch above the table to show them; the switch says how many there are, and appears only when there are some. With more than eight licences, a filter box finds a licence by name or code.
- **Select any row** to see that licence's services directly underneath, on the same tab: how many people hold it, its adoption score against everyone holding a licence and where it ranks among the licences people hold, then a card per service. Each service card shows the licence's activity levels, the comparison population's bar and active share, the difference in percentage points, and where the licence ranks for that service. Use **Compare with** to read it against everyone holding a licence (the default) or any other licence.

With nothing selected, the service cards describe everyone holding a licence: how much each service is used, whichever licence enables it.

### People

**People** (needs **See PII**) lists the most and least active people for everyone holding a licence by default - your champions, whichever licence they hold - or for one licence, picked on the tab or carried over from the licence you selected on **Licences** (its **See who holds it** button opens this tab). Choose the **Service** to rank by and how many people to **Show top** in each list. The two lists use that service only. Below them, browse everyone in the population with server-side sorting, search and paging, and expand a person to see every service for them.

**Search uses UPN or email, not display name.** The current user importer and schema do not store Graph user display names. The explorer does not invent names from email addresses. Department, country and licence names retain their existing Unicode support.

### By department & country

Two tables, **By department** and **By country**, show the people assigned in each department and country and their activity levels in each service, largest first.

The department and country filters and these tables use imported user metadata. An **unknown** demographic means that metadata was not supplied; it is not a real department or country. Breakdowns count distinct people, not the sum of their licence assignments. Large demographic lists are bounded, with truncation indicated.

### Limits

The requested most/least count and page size are each limited to **1-100 users**. Search is limited to **100 characters**. Pages are numbered **1-10,000**. Demographic **breakdowns** show the top 50 departments and top 50 countries by assigned users, and the department/country **filter lists** retain at most 100 options per dimension across a session, saying so when that limit truncates them. Ties are ordered deterministically so changing pages does not arbitrarily reshuffle equal results.

## Reporting dates and coverage

Date ranges are **inclusive UTC dates**, from **7 to 180 days**, ending before the current UTC date. The earliest accepted date is `1753-01-01`. Presets are convenient starting points; a custom selection is validated, not silently rounded to a preset.

The default is **the last four fully settled weeks**: 28 days ending on the latest Sunday at least three days before today in UTC. This gives healthy imports a chance to provide complete evidence instead of defaulting to the still-arriving current week. Custom dates remain exactly the dates you choose.

The **7-, 28-, 90- and 180-day presets** all end on that same settled Sunday and contain exactly the stated number of inclusive dates. The 90- and 180-day options are not rounded to whole weeks. The settlement delay is a default reporting boundary, not a guarantee that every workload has complete coverage.

If the available Copilot evidence consists only of weekly D7 snapshots, an exact 90- or 180-day range can leave a leading portion uncovered because it begins part-way through a week. Healthy imports can therefore still produce partial or unknown Copilot evidence and no least-active ranking. Read the selected source and effective coverage; the report must not silently replace the requested range with a shorter whole-week period.

> **Since Stable 1859** ([PR #820](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/820)). Builds before 1859 import only Microsoft's 28-day per-user Copilot report, so these weekly snapshots never exist there: their 28-day preset measures Copilot from that report by calendar day, which makes someone who used Copilot every working day only *Moderate*, and their 7-day preset falls back to audit evidence or leaves Copilot *Unknown*. From 1859:
>
> - The importer also takes Microsoft's 7-day report once a week, while Microsoft's newest per-user report is dated a Sunday: one extra download a week. Graph serves only the latest 7-day report, so weekly readings start at the first Sunday after upgrading and can't be backfilled.
> - Copilot is measured from those readings, one per Monday-to-Sunday week. The 7-day preset is measured from the first reading, and the 28-day preset once four exist.
> - Until then, or when a Sunday's reading was missed, 28 days that exactly match Microsoft's 28-day report are measured from that report against the period's working days (20 in 28), so an every-working-day user is *High*.
> - The 90- and 180-day presets still leave Copilot partial, with no least-active list for it, because they start part-way through a week. The page now says so, instead of saying a week's reading is missing. Dates that start on a Monday can be measured in full.

Changing a licence, demographic filter, ranking or search preserves the reporting-period selection.

The requested range is not a promise that every source has complete data for it. Read the workload coverage alongside the distributions; on the page, select **Show data sources** under **Where these figures come from** to see it for each service:

| Coverage information | Why it matters |
| --- | --- |
| Effective from/through dates | The evidence actually used may cover less than the requested interval. |
| Source and aggregation granularity | A reporting snapshot is not a precise series of daily events. |
| Report period and sampled dates | Graph can return rolling periods; overlapping snapshots must not be summed. |
| Import freshness and lag | Usage reports are delayed. Unsettled or missing snapshots are not zero usage. |
| Identity matching | Concealed or otherwise unmatchable report identities cannot reliably be joined to assignments. |

The Microsoft 365 measures reuse the settled reporting-window approach used by the other Reports views, including the usage-report settlement lag. Supporting action counts are snapshot averages, not manufactured daily totals.

A snapshot arriving earlier than the end of a requested week portion is only evidence **as of that snapshot**. Likewise, a snapshot present for other users does not prove that a particular person was included. Complete matching per-user evidence is required for a measured zero and the least-active list. Positive partial evidence can still appear in the most-active list, clearly labelled as partial.

## Activity bands and unknown evidence

Bands describe the share of reporting samples with activity:

| Band | Definition |
| --- | --- |
| High | At least 75% of the required samples show activity. |
| Moderate | At least 25%, but less than 75%. |
| Low | Some activity, but less than 25%. |
| No activity | Complete matching evidence, with no activity in the measured samples. This is a *measured* zero, and it is the only zero-like state eligible for the least-active list. |
| Unknown | The evidence needed to classify that user is incomplete or unavailable. |

Inspect each workload's sample counts, source and coverage before comparing populations. These thresholds describe frequency in the available reporting samples, not a common unit of work across Microsoft 365 products.

The page distinguishes **disabled imports**, **not-yet-imported data**, **missing coverage**, **unmatchable identities**, and **partial evidence** from measured zero. Missing evidence must not place a person in the least-active list. An event-only source can prove that an event was observed; absence of an event alone does not establish complete collection or inactivity.

## Export the current snapshot to Excel

Use **Export to Excel** to download a real `.xlsx` workbook containing the displayed aggregate snapshot - including every licence's adoption score and the rows for everyone holding a licence - source coverage, demographic breakdowns, date/filter settings and interpretation notes. The **Licences** sheet has one row per licence and service, after the rows for everyone holding a licence, and lists every licence, including any hidden on screen because nobody holds it. Each licence's people assigned and adoption score repeat on each of its rows, so do not add those columns up.

For a reader with **See PII** and a user view loaded, the workbook also contains the **current most-active list, least-active list and browse page**, with their supporting workload evidence. It is deliberately bounded: it does not silently export the entire directory or rerun a different query.

The workbook records the generation time of the overview and user results. It is built from those cached results, not from a fresh database query that could disagree with the screen. Treat a downloaded workbook containing individual users as organisational data and apply your usual access and retention controls.

If either snapshot has expired, been evicted or is no longer available after a web-process restart, refresh the current view and export again. The endpoint returns an explicit error rather than a workbook containing changed or incomplete results.

## Freshness, failures and performance boundaries

Overview results have a maximum **five-minute** cache lifetime; user pages have a maximum **two-minute** lifetime and never outlive their overview. Both caches are bounded and belong to the web process. Results can therefore expire earlier because of eviction or process restart. In a multi-instance App Service, retain request affinity for a browser's snapshot requests.

The explorer reads each reporting window's per-person activity from SQL once, into a compact model held in the web process: facts per licensed person and their licence memberships, not a person-by-licence object graph. At most two windows are held, each for up to five minutes, and they are shared by every reader; the overview, rankings, search and paging are worked out from that model, and the browser receives only the figures and the bounded lists on screen. One new window loads at a time in each web process: asking for another while one is loading gets *Another licence report is being prepared right now. Try again in a few seconds.* The explorer does not run Copilot Adoption analysis once per SKU.

Identical cold requests share work. A browser cancelling an obsolete request cancels only its own wait, not another caller's shared query. At most four shared report loads are admitted concurrently per web process; a load can issue multiple SQL commands. A 30-second response/publication deadline begins when a shared run is admitted; a late result is rejected and cancellation is requested independently of the loader's cooperation. A timed-out operation keeps its concurrency slot until its SQL resources have finished cancelling or disposing, rather than admitting unlimited replacement queries. Completed JSON responses are capped at 1 MiB.

Four report loads does **not** mean four SQL commands. One overview can hold one eligibility connection plus five workload connections. A process-wide limit allows six concurrent overview worker commands; user-page loads use one connection and command each. With the four-report admission limit, the code-derived mixed-load ceilings are ten open connections and eight active commands. These limits cover licence activity only, not other portal queries or importers.

The page does not use long-running `202` analysis polling. A failed or overloaded query returns a visible retryable error (`503` with `Retry-After`); failure is not presented as an empty successful report. ASP.NET session state remains disabled.
