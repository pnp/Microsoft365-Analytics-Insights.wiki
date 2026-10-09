# Licence activity

> **Availability:** in stable releases. The [measured scale limitations](#measured-scale-limitations-azure-sql-200-400-dtus) below still apply.

**Insights > Licence activity** is a high-level explorer for leaders reviewing Microsoft 365 usage and administrators reviewing licence assignments. It starts with assigned-user counts and separate Teams, Outlook, OneDrive, SharePoint and Copilot activity distributions. It does not analyse content or prompts, buy licences, or remove assignments.

## What the figures mean

| Figure | Interpretation |
| --- | --- |
| Assigned users for a SKU | Distinct users currently present in that SKU's imported assignments. A person assigned two SKUs appears in both. |
| Distinct assigned users | Unique people across the selected demographic population. Do not substitute a sum of SKU assignments. |
| Workload activity | Evidence of that licence holder's activity, not proof that this particular SKU enabled it. Overlapping licences make attribution impossible. |
| Purchased or available seats | Not reported. The existing assignment tables do not establish purchased capacity. |
| Historical period | Activity in the selected reporting period compared with **currently imported assignments**, not proven historical licence ownership. |

These are activity estimates, not productivity, ROI or compliance measures. Low activity is a reason to investigate with the user or department, not sufficient evidence to remove a licence.

> **Licence history.** From the next stable release after build 1846, the user import also records when each user held each licence type, and each licence type's seat counts over time. Copilot Adoption reads it for its past date ranges, but this page doesn't yet, so the *Historical period* row above still applies. See [Database schema → Licence history](Database%20Schema#licence-history).

## Prerequisites and access

The tab stays visible even if imports are disabled. `GraphUsersMetadata` supplies licence-to-user assignments; when it is disabled, the page explains the prerequisite instead of displaying a misleading empty report. Enable **user metadata** in the installer and allow its import to complete.

Microsoft 365 workload measures use the existing `GraphUsageReports` import. Copilot prefers the official per-user `GraphCopilotUsageReports` source where it can answer the selected period, with supported imported evidence used as a fallback. Each workload identifies its source and coverage independently. A missing workload does not hide the feature.

Everyone who can sign in to the portal sees the licence overview, the workload distributions and the department and country breakdowns. The per-person view — the **People** tab, with its ranking, search and paging — and the people in the Excel export need the **See PII** permission, the `Portal.SeePII` app role, enforced from Stable build 1846. See [Portal permissions](Portal%20Permissions).

An earlier pre-release build gated the drill-down behind a `LicenceActivity.ReadUsers` app role. Nothing reads that role any more: if you created it, delete it and its assignments, and assign `Portal.SeePII` instead.

No database migration or installer saved-config schema change is required.

## Explore the population

Start with the SKU overview. Assigned-user counts show the size of each population; each workload has its own distribution rather than an opaque combined score. A licence with zero assigned users still appears.

Department and country filters use imported user metadata. An **unknown** demographic means that metadata was not supplied; it is not a real department or country. Breakdowns count distinct people, not the sum of their licence assignments. Large demographic lists are bounded, with truncation indicated.

Select a licence to inspect its users if you hold **See PII**. Choose the workload to rank, and the number of most-active and least-active users. The two lists use the selected workload only. Browse the rest of the population with server-side sorting and paging.

**Search uses UPN or email, not display name.** The current user importer and schema do not store Graph user display names. The explorer does not invent names from email addresses. Department, country and licence names retain their existing Unicode support.

The requested most/least count and page size are each limited to **1-100 users**. Search is limited to **100 characters**. Pages are numbered **1-10,000**. Demographic **breakdowns** show the top 50 departments and top 50 countries by assigned users, and the department/country **filter lists** retain at most 100 options per dimension across a session, saying so when that limit truncates them. Ties are ordered deterministically so changing pages does not arbitrarily reshuffle equal results.

## Reporting dates and coverage

Date ranges are **inclusive UTC dates**, from **7 to 180 days**, ending before the current UTC date. The earliest accepted date is `1753-01-01`. Presets are convenient starting points; a custom selection is validated, not silently rounded to a preset.

The default is **the last four fully settled weeks**: 28 days ending on the latest Sunday at least three days before today in UTC. This gives healthy imports a chance to provide complete evidence instead of defaulting to the still-arriving current week. Custom dates remain exactly the dates you choose.

The **7-, 28-, 90- and 180-day presets** all end on that same settled Sunday and contain exactly the stated number of inclusive dates. The 90- and 180-day options are not rounded to whole weeks. The settlement delay is a default reporting boundary, not a guarantee that every workload has complete coverage.

If the available Copilot evidence consists only of weekly D7 snapshots, an exact 90- or 180-day range can leave a leading portion uncovered because it begins part-way through a week. Healthy imports can therefore still produce partial or unknown Copilot evidence and no least-active ranking. Read the selected source and effective coverage; the report must not silently replace the requested range with a shorter whole-week period.

Changing a licence, demographic filter, ranking or search preserves the reporting-period selection.

The requested range is not a promise that every source has complete data for it. Read the workload coverage alongside the distributions:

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

Use **Export to Excel** to download a real `.xlsx` workbook containing the displayed aggregate snapshot, source coverage, demographic breakdowns, date/filter settings and interpretation notes.

For a reader with **See PII** and a user view loaded, the workbook also contains the **current most-active list, least-active list and browse page**, with their supporting workload evidence. It is deliberately bounded: it does not silently export the entire directory or rerun a different query.

The workbook records the generation time of the overview and user results. It is built from those cached results, not from a fresh database query that could disagree with the screen. Treat a downloaded workbook containing individual users as organisational data and apply your usual access and retention controls.

If either snapshot has expired, been evicted or is no longer available after a web-process restart, refresh the current view and export again. The endpoint returns an explicit error rather than a workbook containing changed or incomplete results.

## Freshness, failures and performance boundaries

Overview results have a maximum **five-minute** cache lifetime; user pages have a maximum **two-minute** lifetime and never outlive their overview. Both caches are bounded and belong to the web process. Results can therefore expire earlier because of eviction or process restart. In a multi-instance App Service, retain request affinity for a browser's snapshot requests.

The explorer aggregates, ranks, searches and pages in SQL. It does not load the entire user-by-licence population into the browser or web process and does not run Copilot Adoption analysis once per SKU.

Identical cold requests share work. A browser cancelling an obsolete request cancels only its own wait, not another caller's shared query. At most four shared report loads are admitted concurrently per web process; a load can issue multiple SQL commands. A 30-second response/publication deadline begins when a shared run is admitted; a late result is rejected and cancellation is requested independently of the loader's cooperation. A timed-out operation keeps its concurrency slot until its SQL resources have finished cancelling or disposing, rather than admitting unlimited replacement queries. Completed JSON responses are capped at 1 MiB.

Four report loads does **not** mean four SQL commands. One overview can hold one eligibility connection plus five workload connections. A process-wide limit allows six concurrent overview worker commands; user-page loads use one connection and command each. With the four-report admission limit, the code-derived mixed-load ceilings are ten open connections and eight active commands. These limits cover licence activity only, not other portal queries or importers.

The page does not use long-running `202` analysis polling. A failed or overloaded query returns a visible retryable error (`503` with `Retry-After`); failure is not presented as an empty successful report. ASP.NET session state remains disabled.

### Measured scale limitations: Azure SQL 200-400 DTUs

The real Azure review used the same synthetic 300,000-user, 50-SKU database at **S4 / 200 DTUs** and **S6 / 400 DTUs**, with 7.8 million rows in each workload activity table. **Neither tier passed full acceptance.** Each SQL command retained its 20-second timeout, and each shared response retained its 30-second publication deadline.

| Observed result | S4 / 200 DTUs | S6 / 400 DTUs |
| --- | --- | --- |
| Instrumented 7-day HTTP overview median | 11.937 seconds | 7.341 seconds |
| Exact 180-day HTTP overview | 503 / timeout | 503 / timeout |
| Completed cold/warm user pairs | 750 of 1,500 required | 750 of 1,500 required |
| Managed/private process growth | 135.4 / 146.6 MiB | 152.4 / 160.5 MiB |

The full narrow-window user matrix, search, paging, demographic views, concurrency and Excel cases completed. The first wide overview stopped the remaining matrix, and memory growth exceeded the predeclared 128-MiB bound. **The first uninstrumented 7-day adapter repeat also timed out at both tiers**, so the instrumented narrow medians are not a guarantee that choosing seven days avoids the problem.

This was the real API/cache/SQL/export logic with an in-process HTTP client and server, including the SQL network path. It was not an IIS/App Service/Entra deployment test; SQL buffer/plan caches were retained and uncontrolled. Actual plans identified aggregation spills and expensive access paths. No permanent index, schema change, narrower date range or larger production timeout was introduced.

Treat a retryable error as a real unavailable result, not evidence of zero activity. Do not repeatedly retry a wide window and assume a larger timeout or SKU will fix it. These are **historical synthetic review results**, recorded in [PR #458](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/458), which is now closed without a merge. They are not a fresh acceptance test of the upcoming release. The diagnostics below do not establish improved target-tier performance.

### Historical follow-up and evidence limits

[PR #457](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/457) proposed query and snapshot-consistency follow-up and is also closed without a merge. Do not treat either closed draft as the current release PR, or its proposed changes as proof that the acceptance matrix above now passes. Use the installed build's measurements and current release notes for that conclusion.

Privacy-safe `LicenceActivityLifecycle` events identify a run, stage and duration without logging query text, user payloads, search terms or filter values. Use these alongside SQL execution diagnostics to distinguish query execution, materialisation, projection, publication and web-host shutdown. Do not enable broad SQL/parameter logging against tenant data for this report.

### Diagnosing an entire service shown as Unknown

**Upcoming .NET Framework release:** #739 adds the `CoverageWeek` and `WorkloadEvidence` stages below. Stable build 1850 does not emit those two stages. The existing optional save diagnostics remain separate.

**Unknown is not zero usage.** For the Microsoft 365 usage-report sources, a single incomplete week makes the activity band Unknown for **every** licence holder across the selected period, even when earlier weeks contain positive activity. This is a period-wide coverage decision, not evidence that an E5 holder never used Outlook or another service. It applies to every licence, not just E5.

Builds with the coverage diagnostics emit two additional stages of `LicenceActivityLifecycle` into the deployment's own Application Insights:

| Stage | Evidence |
| --- | --- |
| `CoverageWeek` | One event per service/week portion, with UTC `FromUtc`, `ToUtc`, `MissingDates`, expected/present day counts, and `Selected`. `Reason` is `Complete`, `MissingReportDays` or `Unsettled`. |
| `WorkloadEvidence` | One event per service after evidence loading: source, coverage status, expected/observed weeks, `GroupFiltered`, and distinct users with rows, activity and complete frequency evidence. These are the shared, unfiltered population's counts, **not** the selected SKU's counts. |

Open Licence activity and wait for a newly prepared snapshot. A cold read model emits these events; a cache hit or changing only the selected licence does not. The source read model lives for up to five minutes, so wait for expiry and refresh if necessary. Group events by `RunId`; parallel workloads can interleave.

```kusto
customEvents
| where timestamp > ago(24h)
| where name == "LicenceActivityLifecycle"
| where tostring(customDimensions.Stage) in ("CoverageWeek", "WorkloadEvidence")
| extend RunId=tostring(customDimensions.RunId),
         Stage=tostring(customDimensions.Stage),
         Workload=tostring(customDimensions.Workload)
| project timestamp, RunId, Stage, Workload,
          Reason=tostring(customDimensions.Reason),
          FromUtc=tostring(customDimensions.FromUtc),
          ToUtc=tostring(customDimensions.ToUtc),
          MissingDates=tostring(customDimensions.MissingDates),
          CoverageStatus=tostring(customDimensions.CoverageStatus),
          GroupFiltered=tostring(customDimensions.GroupFiltered),
          ExpectedDays=tolong(customMeasurements.ExpectedDays),
          PresentDays=tolong(customMeasurements.PresentDays),
          Selected=tolong(customMeasurements.Selected),
          ExpectedSamples=tolong(customMeasurements.ExpectedSamples),
          ObservedSamples=tolong(customMeasurements.ObservedSamples),
          UsersWithRows=tolong(customMeasurements.UsersWithRows),
          UsersWithActivity=tolong(customMeasurements.UsersWithActivity),
          UsersWithCompleteEvidence=tolong(customMeasurements.UsersWithCompleteEvidence),
          DroppedEvents=tolong(customMeasurements.DroppedEvents)
| order by RunId asc, timestamp asc
```

`CoverageStatus=partial`, fewer observed than expected samples, and `UsersWithActivity > 0` confirms that the whole-period rule is hiding a **frequency classification**, not that all usage is absent. Narrowing the selection to complete, settled weeks should make that service measurable. `GroupFiltered=true` separately means that absence of a person's report rows cannot prove inactivity, even across a complete period.

**A missing report date only means no rows are stored for it.** Coverage probes for at least one row per day using the report table's date index; it does not have a per-day successful-import marker. An empty successful Graph response or a response whose rows are all excluded can therefore look like a failed import. Conversely, one stored row does not prove that a full day's save finished. These diagnostics expose the current rule without relaxing it or manufacturing zero-activity rows.

To distinguish those causes prospectively, temporarily set the App Service application setting **`AI_USAGE_REPORT_SAVE_DIAGNOSTICS=true`** for the Office365ActivityImporter. This activates the existing aggregate save-stage diagnostics; it does not turn on debug or SQL-parameter logging. Allow an import to run. The dated `RowsProcessed` events report the **requested** report date, input rows, missing identifiers, out-of-scope rows and added/changed/unchanged rows. Remove the setting afterwards to stop the extra instrumentation.

```kusto
customEvents
| where timestamp > ago(24h)
| where name == "UsageReportSaveStage"
| where tostring(customDimensions.LoaderType) == "OutlookUserActivityLoader"
| where tostring(customDimensions.Stage) in ("RowsProcessed", "SaveCompleted", "SaveFailed")
| project timestamp,
          RunId=tostring(customDimensions.RunId),
          Stage=tostring(customDimensions.Stage),
          ReportDateUtc=tostring(customDimensions.ReportDateUtc),
          Outcome=tostring(customDimensions.Outcome),
          ExceptionType=tostring(customDimensions.ExceptionType),
          InputRows=tolong(customMeasurements.InputRowCount),
          MissingIdentifiers=tolong(customMeasurements.MissingLookupValueRowCount),
          OutOfScope=tolong(customMeasurements.OutOfScopeRowCount),
          Added=tolong(customMeasurements.AddedRowCount),
          Changed=tolong(customMeasurements.ChangedRowCount),
          Unchanged=tolong(customMeasurements.UnchangedRowCount)
| order by timestamp asc
```

For a missing date, `RowsProcessed` with zero input rows followed by `SaveCompleted` indicates an empty response was successfully processed, not a failed SQL save. If missing-identifier and out-of-scope counts account for every input row, filtering explains why no rows were written. Zero added/changed rows with **nonzero unchanged rows** is a normal successful re-import, not missing coverage. `SaveFailed` identifies a save failure by exception type only. A download failure occurs before saving: inspect the existing importer exception and `Loading OutlookUserActivityLoader for date` / `Finished loading OutlookUserActivityLoader for date` traces in the same UTC window.

These events cannot reconstruct an old import, and finalized dates can be skipped on later cycles. No dated event for a day is therefore not proof of failure. Keep customer event exports, raw exceptions, identifiers and actual counts out of public issues, PRs and this wiki; share diagnostic results through an approved private channel.
