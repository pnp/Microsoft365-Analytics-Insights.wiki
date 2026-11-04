[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Source Reference**

## 4. Data sources and their caveats

| Source | Covers | Caveats the UI must state |
|---|---|---|
| **Copilot audit log** (`copilot_chats`, from `Audit.General`) | Every user, licensed or not; per-app; matches the selected period exactly | Needs the Copilot audit import. Activity API events arrive 2–3 days in arrears |
| **Microsoft Copilot usage report** | Licensed users only | Unusable when the tenant conceals user information. Its window is Microsoft's, not the one selected |
| **Microsoft Copilot usage report — tenant summary** (`copilot_user_count_log`) | Microsoft's own tenant totals: prompts submitted and average prompts per active user | Licensed users only, Copilot as a whole rather than agents alone, Microsoft's own report period and date. Never added to audit figures. See [4.1](#41-microsofts-tenant-prompt-figures) |
| **Microsoft 365 usage reports** (Teams / Outlook / SharePoint / OneDrive) | Workload activity, used to find heavy users without a licence | A dated snapshot, not a period total. Published a few days in arrears |
| **User metadata** (licences, department, manager, account status) | The licensed population and all segmentation | Without it there is no denominator and no segmentation. For a past date range the licensed population comes from licence history, but every attribute is today's (§3.7) |

Licence classification is **listed in full on the page**, including the SKUs that were *excluded*, because Microsoft ships Copilot-branded SKUs that are not a Microsoft 365 Copilot licence (Copilot Studio, Copilot for Sales) and ships new licence SKUs regularly. The licensed population must be checkable rather than taken on trust.

### Cowork comes from the Copilot audit log only

Every figure about Cowork **use** comes from **Cowork interactions in the Copilot audit log**, labelled as interactions, never tasks. Microsoft's per-user Cowork usage report is a Microsoft 365 admin-centre page (**Copilot → Cowork → Usage**) with CSV export, not a supported Graph report function in this release. The product does not import it. Where the guide names a manually readable admin-centre figure, it identifies that separate source.

Builds from Stable 1833 to 1846 tried to import the report from a Graph function that doesn't exist (see [Known issues](Known%20Issues#daily-graphhttp-400-exceptions-for-getmicrosoft365copilotcoworkusageuserdetail)). No tenant ever received a row from it, so every figure about Cowork use ever shown was already audit-derived, and no real figure changes. Everything that only the report could have supplied is removed:

- Cowork task counts, the scheduled versus user-initiated split, and the automation ratio;
- 7-day retention, report active days and report last activity;
- credits per Cowork task, the report's snapshot date and period, and the matching CSV columns and workbook rows;
- in the Cowork time-saved model, the "tasks already running" row and the minutes-per-task input. Everyone in the estimate, including people already using Cowork, is modelled from the work they already do by hand.

**Observed Cowork use** and its regular-use tiers come only from the Copilot audit log. A person has used Cowork when the audit log shows at least one Cowork interaction, and is established when those interactions fall on at least `CoworkRegularMinActiveDays` (3) active days.

**Predicted readiness and the modelled time saved are not audit-only.** They also use the ordinary Microsoft 365 usage reports (Teams messages and meetings, email, and files viewed or edited) to measure each person's coordination load, alongside their Copilot fluency from the audit log. They don't use a Cowork-specific report. Without the Microsoft 365 usage-report import, nobody can be identified as a Cowork candidate; see [Copilot Adoption permissions](Copilot%20Adoption%20permissions).

**API change.** The Copilot Adoption API's JSON no longer contains these 22 properties. None was added or renamed:

`coworkAutomationRatioPct`, `coworkCreditsPerTask`, `coworkMinutesSavedPerTask`, `coworkReportActiveDays`, `coworkReportLastActivityDate`, `coworkReportRetainedUser`, `coworkReportRetainedUsers`, `coworkReportRetentionPct`, `coworkReportScheduledTasks`, `coworkReportTotalTasks`, `coworkReportUserInitiatedTasks`, `coworkReportUsers`, `coworkTasks`, `coworkTasksPerActiveUser`, `coworkTaskUsers`, `coworkUsageReportAvailable`, `coworkUsageReportDate`, `coworkUsageReportPeriodDays`, `observedCoworkTasks`, `observedTaskRateUsers`, `observedTasksPerPersonPerMonth` and `projectedCoworkUsers`.

`coworkAuditUsers` stays, and always equals `coworkUsers`. An old workbook link that still carries a `coworkMinutesSavedPerTask` parameter has it ignored.
### 4.1 Microsoft's tenant prompt figures

**Available in 1852.** These are Microsoft's published figures in their own unit and period, not a replacement denominator for audit-derived adoption.

Since Stable build 1833 the usage-report import has stored the tenant summary of Microsoft's Copilot usage report (`getMicrosoft365CopilotUserCountSummary`, version 2) in `copilot_user_count_log`. The page now reads it (#642) and shows Microsoft's **own** figures, exactly as the report states them, in Microsoft's own unit:

| Figure | Summary / *Snapshot facts* key | Microsoft's definition |
|---|---|---|
| Prompts submitted | `microsoftReportPromptsSubmitted` | "Total prompts submitted": the prompts users sent to Copilot Chat in the period |
| Prompts per active user | `microsoftReportAveragePromptsPerActiveUser` | "Average prompts submitted": the mean per active user, with Microsoft's definition of active |
| Report date | `microsoftReportDate` | The last day of the report period (Microsoft's refresh date) |
| Report period | `microsoftReportPeriodDays` | The period's real length in days |
| Report version | `microsoftReportVersion` | `v1` or `v2`, as the import recorded it |

**Which report.** The importer requests the 28-day summary in version 2 and falls back to the 30-day summary when a tenant only serves version 1 (Graph accepts D28 only in version 2, and D30 only in version 1). The page reads the stored period closest to 28 days, then the most recent report date for it whose row set is complete — its *Any App* row, where the tenant figures live, exists. It is Microsoft's latest report, as the admin centre shows it, so its period ends on Microsoft's date rather than on the page's. A past date range never reads a report dated after the range.

**Where it appears.** One line under the headline figures on the Executive and Analyst views, naming Microsoft's report as the source and stating its period and report date (for example *28-day period to 5 Oct 2026*). In the workbook: the *Headline figures* sheet (its own block, after the audit-derived totals), the *Report* sheet's data sources, *Snapshot facts* (the keys above) and a paragraph on *How this is calculated*.

**Caveats the surface states:**

- **Scope differs.** Microsoft counts Copilot as its report covers it, not agents alone, so these are **not** the agent measure charted in Microsoft's 2026 Work Trend Index. No Work Trend Index figure, or any other external benchmark, is shown beside them (#547).
- **Population differs.** Microsoft's report covers licensed users only; the audit-derived figures on the page also include unlicensed Copilot Chat.
- **Never added to audit interaction counts** (#534). A prompt and an audit-log interaction are different units, so *Total interactions* contains no Microsoft prompt count, and nothing on the page sums or averages the two.

**Blank, never zero.** A figure Microsoft did not report — version 1 of the report has no prompt counts — is a dash on the page with the reason beside it, and blank on *Snapshot facts*. With no summary imported at all, the line is not shown and every key is blank. A zero that Microsoft actually reported is shown as zero.

**Concealed user information does not affect these figures.** The import records concealment only against the per-user report (`copilot_usage_report_import_log.is_upn_obfuscated`); the tenant summary carries no identities, so a concealed per-user run neither blanks nor zeroes it.

**No agent figures from this report.** Microsoft's published version 2 schema for the tenant summary ([Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusercountsummary)) lists Any App, the Office apps, Copilot Chat, Edge, Microsoft 365 Copilot and Copilot Chat (work/web) — no agents surface. The only agent signal in Microsoft's usage reports is the per-user *Copilot Agent Last Activity Date*. Agent figures on this page come from the audit log.

**Filtered views.** These are tenant totals with no per-person detail, so a view narrowed to an email domain or a user filter keeps them whole, badges the line *Tenant-wide*, and names them in the filter banner among the sections that stayed tenant-wide.

**Cost.** One query in its own analysis step (`MicrosoftReportFigures`, step and query alike), seeking the table's unique index `(report_type, report_period_days, report_date, app_name)`. The table holds one row per Copilot surface per refresh date and is cleaned with the other usage reports, so the cost does not grow with tenant size. The SQL is on the Analyst view's line.

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Agent Measures](Copilot%20Adoption%20Agent%20Measures) · [Next: Copilot Adoption Screen Reference](Copilot%20Adoption%20Screen%20Reference)
