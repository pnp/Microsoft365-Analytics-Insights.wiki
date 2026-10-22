[Work Trend Index](Work%20Trend%20Index) → **WTI Outcomes and Comparisons**

## What can we say about time and productivity?

Stable build 1850 already has **three time-saved models**. All produce labelled ranges of hours, not measured minutes at work, currency, cost savings or ROI.

| Model and location | Inputs and algorithm | Population/window and confidence limit |
|---|---|---|
| **Seat holders' time saved (modelled)**: headline and Licensed users detail/workbook | Observed audit actions restated as `actions × 28 / periodDays`, multiplied by credits: Outlook **6 min/action**, Word/PowerPoint/Excel **6**, distinct Teams meeting **30 min/person/meeting**, other surfaces **0** by default; divide minutes by 60 | Existing seat holders for the report. Meetings take precedence; agents/Cowork and report-only users are excluded. The meeting credit is a fixed fallback, not imported meeting duration. Observed inputs do **not** make the resulting hours measured |
| **Licence estimate (modelled)**: Licence opportunities | Report-derived per-active-day meetings, sent/read email and documents restated to a 28-day working month, multiplied by visible assumed minutes per item; sum and divide by 60 | The labelled potential-seat cohort: recommended candidates, unlicensed Chat users or all candidates as offered. Dated workload evidence and candidate caps limit coverage; this forecasts what a licence might enable |
| **Cowork estimate (modelled)**: Cowork | For each workload kind: monthly volume × assumed delegable share × assumed minutes; sum and divide by 60 | The labelled readiness/workload cohort. Projected delegated tasks are a model, not observed completed or autonomous tasks, including for people already using Cowork |

The low end applies the shared conservative fraction, **50% by default**, to the high estimate. This is an assumption range, **not a statistical confidence interval**. Reader-entered time credits/shares stay in that browser tab and are carried into that reader's workbook; they are not the tenant-wide score-settings editor.

**Never add the three estimates together**, especially the licence and Cowork forecasts. They answer different decisions and can overlap in work. Copilot Adoption deliberately shows no monetary return. Microsoft's [assisted-hours methodology](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard#details-on-the-copilot-assisted-hours-metric) provides context for credits, not validation that your employees saved those hours.

A missing audit input or failed estimate query withholds the seat-holder estimate; a successful query with no credited actions can produce a real zero. A zero default credit for Chat means “uncredited by this model”, not “Chat has no value”.

Read **Cowork observed interactions**, **readiness predictions**, **projected tasks** and **billing** separately. No imported Graph Cowork-task report supplies an automation ratio, retention or scheduled-run counts here. Copilot Studio capacity is not Cowork funding/headroom. The estimates answer opportunity sizing, not realised productivity.

## Make the comparison repeatable

### Build a defensible baseline

1. Write down the **local question, eligible population, installed build, report period, filters, licence classification and effective settings**. Prefer equal settled windows when recent feed lag matters; do not assume a rolling window and a past settled range have the same population.
2. Check completed imports, source dates, history coverage, unknown origins/statuses, privacy floors and caps. Export **Excel report** before the intervention. Store it as organisational data, not in a public issue.
3. Run the intervention and document other changes: licence allocations, reorganisations, reporting configuration, model/taxonomy changes and the services made available.
4. Export a comparable follow-up. Keep **the same build, period length, scope and settings**. Use the Report/Settings sheets to establish that, not the filename alone. Read counts together with rates.
5. In 1852, use [Compare-CopilotAdoptionWorkbooks.ps1 and its procedure](Copilot%20Adoption%20Snapshot%20Comparison#5d-taking-a-baseline-and-comparing-two-exports). It refuses mismatched build/settings/period length/scope unless deliberately forced. Dates can move; unequal lengths or changed filters cannot silently pass as fair comparisons.

The **Snapshot facts** sheet in 1852 recursively exposes nested scalar facts under stable keys, preserving nullable values as blanks. Fixed breakdown members and list **counts**, not tenant names as keys, support comparison. A blank is unknown, not zero; a detail-list count can move because of a cap or access change. Workbook person sheets are separately capped at **20,000 rows by default**, without reducing aggregates over the scored population; read their truncation notes.

**Leadership comparison** has its own sheet and refresh timestamp, outside Snapshot facts and the comparison script. **Run diagnostics** has its own operational sheet, also outside comparable adoption facts. Prompt categories and DLP governance are separate reports; do not assume their results are in the adoption workbook.

The product keeps imported history, **not saved closed-period analysis/SQL views**. Re-exporting an earlier period under a new build can align counting rules if the evidence survives, but today's organisational attributes/leadership membership remain current and old unpaired rows cannot magically be reconstructed. A new build can change how usage is counted; that is not adoption growth.

### Add experience and outcomes outside the product

Use an approved survey to investigate useful scenarios, confidence verifying output, manager support and freedom to redesign work. Use approved operational measures for quality, turnaround or outcomes. Keep exact survey wording, recall period, respondent/eligible counts and response rate; compare only appropriate privacy-safe aggregates.

The solution **does not import a WTI questionnaire or join survey responses to people**. The [survey comparison guidance](Copilot%20Adoption%20Reviews%20and%20Exports#pairing-usage-with-an-employee-survey) recommends at least ten respondents, or a stricter approved floor, plus complementary-group protection. Survey percentages describe respondents; adoption percentages describe eligible analysed users. A local survey is not Microsoft's validated readiness index.

If usage and reported support both rise, the programme may merit further investigation. Changed access, population, work mix, response bias and concurrent interventions still prevent a causal conclusion.

## When a figure is blank

Do not replace a dash with zero in a presentation or spreadsheet.

| Symptom | Check first | Reader-safe conclusion |
|---|---|---|
| No scored seat population | Completed directory/licence import, included seat SKUs, scope and history | No usable denominator yet, not “nobody uses AI” |
| Growth window blank | Retained history reaches its first day, some Copilot data inside, successful source read | That window is unmeasured; no growth ratio |
| Breadth/depth/builders blank | Agent–person cap, origin read, period coverage, separate authoring import | Evidence missing/withheld, not zero workflows or makers |
| Manager or leadership comparison blank | Unknown/capped manager evidence; leadership pending/failed/stale read; small cohort/complement; narrowed scope | The comparison is not reportable; roles cannot override it |
| Category chart empty or gapped | History import and service plan, durable opt-in, compatible model, immutable version, ten-person floors and run counters | The sample is insufficient/withheld; not a complete zero-intent population |
| Microsoft prompt field blank | Source report version/date and a successful summary import | Microsoft did not supply that field; do not derive it from audit totals |
| Adoption report refuses after a settings read | Table endpoint/DNS/runtime permissions and ten-second deadline | Effective rules unavailable; cached/default substitution would be unsafe |
| Billing connection required or failed | The optional delegated administrator connection, consent, renewal and completed import phases | No usable consumption evidence, not zero billed use |

For an operational investigation, use [Monitoring](Monitoring), [Troubleshooting](Troubleshooting) and the linked feature setup pages. Do not post production workbooks, tenant identifiers, raw prompts, payloads, logs or unreviewed screenshots in public issues.

---

[Return to Work Trend Index](Work%20Trend%20Index) · [All topics in this guide](Work%20Trend%20Index#guide-topics)

[Previous: WTI Prompts and Governance](WTI%20Prompts%20and%20Governance)
