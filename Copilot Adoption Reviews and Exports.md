This page is for **Copilot programme leads** who need to act on Copilot Adoption: run a licence reclaim review, plan an enablement programme, see what changed after a programme, and compare usage with an employee survey. It also explains the Excel report and how to compare two of them.

**On this page:** [Three things people actually use it for](#three-things-people-actually-use-it-for) · [Comparing two exports](#comparing-two-exports) · [Pairing usage with an employee survey](#pairing-usage-with-an-employee-survey) · [The Excel report](#the-excel-report)

---

## Three things people actually use it for

### 1. A licence reclaim review before renewal

1. Set the period to **Last 90 days** — a longer window is fairer before taking a licence away.
2. Note **Reclaimable licences** on **Executive view**: the Certain and Probable [reclaim tiers](Copilot%20Adoption%20Metrics%20Reference#reclaim-tiers). Before acting, confirm import coverage and dates, when each licence was assigned (the grace period counts from when the account was created, not from the licence assignment), and that people on leave or service accounts have a [reclaim exclusion](Copilot%20Adoption%20Settings#excluding-people-from-reclaim).
3. **Licensed users** → filter band **Never used** → export. No usage was observed in the available history; confirm the person's needs rather than treating it as proven zero business value.
4. Filter band **Dormant** → export. These tried Copilot and stopped — worth a conversation before you reclaim.
5. Tick **Disabled accounts only** → export. Review these through your normal licence-removal process; the tool recommends, it does not remove licences.
6. Cross-check the **Licensed and unlicensed side by side** table. A department with idle licences *and* heavy unlicensed use is a reallocation, not a purchase.

### 2. Planning an enablement programme

1. **Adoption funnel** → find the biggest drop. That tells you the *kind* of problem.
2. **Enablement plan** → the size of each job.
3. **The shape of adoption** → whether your typical user differs from your champions on frequency, depth or breadth. If they match on frequency but not breadth, more "use Copilot more often" training is wasted effort — they already do, just in one place.
4. **Adoption by department**, worst first, is your running order.
5. **Frequency vs intensity** → *frequent but shallow* departments need richer scenarios; *deep but occasional* ones need a reason to come back tomorrow.
6. **Usage concentration** → if the top decile does most of it, your programme is propped up by enthusiasts and will collapse when they change team.

For enablement, use the action's linked Microsoft resources rather than treating a score as a plan on its own. The guidance links include the [2026 Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization) for **Build a first habit** and **Recruit as advocate**. It is context, not an external score or target applied to your tenant.

### 3. Checking what changed after a programme

1. **Before you start**, download the **Excel report** and keep it.
2. Run your programme.
3. Download it again with the **same period length**.
4. Compare the **Report**, **Settings** and **Snapshot facts** sheets. Keep the same build, population/filter and period length; a changed denominator or scoring rule can move a rate without adoption changing.

To compare the two files, use [the workbook comparison script](#comparing-two-exports). It requires Windows PowerShell 5.1 or PowerShell 7, not Excel, and refuses mismatched builds/settings/periods/scopes unless explicitly forced. A blank is unknown, not zero. Leadership comparison is on its own sheet and is not compared by the script.

> **Check the thresholds match.** The tuning is adjustable. If someone changed a band boundary between the two runs, "adoption went up" might just mean the bar moved. Both files record what they used.

> **Forgot the "before" file?** A past date range can recreate it afterwards, for example the calendar quarter before the programme against the one after. It is only as good as the licence history behind it, though: a period before licence history began is approximate, and a past range has no named lists. See [Choosing the reporting period](Copilot%20Adoption%20User%20Guide#choosing-the-reporting-period).

---

## Comparing two exports

The portal does not save a baseline or a previous analysis. It does keep imported history, so a retained past range can be analysed again; that is not a saved point-in-time result. Keep an exported workbook as the baseline.

The workbook's **Snapshot facts** sheet and the `Compare-CopilotAdoptionWorkbooks.ps1` script support a mechanical comparison after checking comparability. Use the script and exports from the matching released build, not later `dev` changes. The script isn't in the release zips: download it from the repository at the tag of your installed build, for example [`1857`](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/1857/scripts/CopilotAdoption/Compare-CopilotAdoptionWorkbooks.ps1).

### The procedure

1. **Use a 28-day period.** Choose **28 days** on the Copilot Adoption page, and use the same length for every export you will compare. It matches Microsoft's own D28 usage reports, and many figures are totals over the period, so files with different period lengths can't be compared.
2. **Export at the start.** Select **Excel report** before the programme starts, and keep the file. That file *is* the baseline: nothing in the product remembers it.
3. **Export again later**, for example after 90 days, for the same population (the same email domain and people filters, or none) and without changing any setting in between.
4. **Run the script on the two files.** It runs in Windows PowerShell 5.1 or PowerShell 7 and needs no modules and no Excel:

   ```powershell
   .\Compare-CopilotAdoptionWorkbooks.ps1 -Before .\copilot-adoption-28d-2026-01-05.xlsx -After .\copilot-adoption-28d-2026-04-05.xlsx
   ```

   To review the comparison in Excel, write a private CSV instead. It is UTF-8 with a byte-order mark, so Excel opens non-Latin text correctly:

   ```powershell
   .\Compare-CopilotAdoptionWorkbooks.ps1 -Before .\copilot-adoption-28d-2026-01-05.xlsx -After .\copilot-adoption-28d-2026-04-05.xlsx -Format Csv -OutFile .\copilot-adoption-change.csv
   ```

   Windows blocks a script downloaded from the internet under the `RemoteSigned` execution policy. Read it, then run `Unblock-File .\Compare-CopilotAdoptionWorkbooks.ps1`.
5. **Don't run `Clean Old Data Data.sql` if you want history for a year-long comparison.** The script is run by hand and keeps only one month of several sources: it deletes older Microsoft 365 usage reports and Microsoft's Copilot usage reports, which this tool reads, and the optional AI interaction history, which it doesn't. It keeps the Copilot audit interactions, so the audit-based figures for an earlier period can still be recalculated. The licence-opportunity, Cowork-readiness and Microsoft-report figures for that period can't. You need to re-export an earlier period exactly when the product has been upgraded between your two exports (see below), so your exported files become the only complete record.

Sample output, from synthetic data:

```text
Copilot Adoption workbook comparison
====================================
Before: C:\Baselines\copilot-adoption-28d-2026-01-05.xlsx
        generated 2026-01-05, period 2025-12-09 to 2026-01-05 (28 days), build <same-release-build>
After:  C:\Baselines\copilot-adoption-28d-2026-04-05.xlsx
        generated 2026-04-05, period 2026-03-09 to 2026-04-05 (28 days), build <same-release-build>

Comparability
  OK        Product build             <same-release-build>
  OK        Settings                  79 options identical (fromUtc, toUtc and toExclusiveUtc place the period in time and are not compared)
  OK        Reporting period length   28 days
  OK        Population scope          Whole tenant

Cautions
  - Interpretation: Observational scope comparison only: matching scope text does not prove fixed membership, disjoint groups or comparable source coverage. No control-adjusted change or intervention effect is estimated. Modelled hours are not observed time saved.

Snapshot facts: 8 changed, 0 added in a later build, 0 removed in the later build, 1 blank in one file, 218 unchanged.
A blank value is unknown, never zero, so no change is calculated for it.

Key                     Before                  After                   Change          Note
---                     ------                  -----                   ------          ----
activeUsers             1200                    1275                    +75
adoptionRatePct         48                      51                      +3
agents.activeAgents     12                      18                      +6
agents.agentUsers       340                     410                     +70
coworkAdoptionPct       12.5                                                            blank in the later file - unknown now, so no change is calculated
fromUtc                 2025-12-09              2026-03-09              +90 days
generatedUtc            2026-01-05              2026-04-05              +90 days
toUtc                   2026-01-05              2026-04-05              +90 days
unlicensed.activeUsers  900                     820                     -80
```

Read a rate together with its count. `adoptionRatePct` rising while `activeUsers` stays flat means the number of licences fell, not that more people used Copilot.

### What the script checks before it compares

| Check | Where it reads it | Why it must match |
|---|---|---|
| **Product build** | *Report* sheet, "Product build" | A figure moves when adoption moves, *or* when the product changes how it counts it |
| **Every setting** | *Settings* sheet: every key except `fromUtc`, `toUtc` and `toExclusiveUtc`, which place the period in time | A threshold that moved changes the figures without adoption changing |
| **Reporting period length** | *Report* sheet, "Period covered" | Many figures are totals over the period |
| **Population scope** | *Report* sheet: the title, the banner lines above the table and "Population". These show an email-domain narrowing, the reader's people filter, an administrator's filter, and attributes a filter names that no longer exist | A narrowed file compared with a wider one reads as a collapse in every headcount |

If any check fails, the script names each failed check, shows both values, and exits with code **1** without comparing anything. If the product was upgraded between your two exports, the fair fix is to export the earlier period again under the current build: choose an explicit date range on the Copilot Adoption page. `-Force` compares anyway and prints the failed checks at the top of the report and on the error stream. Some of the change it shows may then come from the product rather than from adoption.

The comparison is observational. It checks that the written scope matches, not that it still contains the same people. It also prints **cautions** that don't stop the comparison: one file exported with the See PII permission and the other without it (the row counts of lists that name people differ for that reason alone), a file whose figures are incomplete because a query failed, and two files given the wrong way round.

### What the script reports

Every *Snapshot facts* key whose value changed, with the value before, the value after and the change: a difference for numbers, and a number of days for dates. `-IncludeUnchanged` lists every key. A note marks a key that is:

- **added in a later build**: only the later file has it, so the earlier export has no value for it. This is a product change, not a failure;
- **removed in the later build**: only the earlier file has it;
- **blank in one file**: the figure was unknown when that file was produced. A blank is never read as zero, so no change is calculated.

The script reads only the *Report* sheet's header, *Snapshot facts* and *Settings*. It never reads *Run diagnostics*, whose keys depend on which steps of the run reported. Exit codes: **0** the comparison was produced, **1** the files aren't comparable, **2** a file couldn't be read or isn't a Copilot Adoption workbook. `Get-Help .\Compare-CopilotAdoptionWorkbooks.ps1 -Full` describes every parameter.

For what each *Snapshot facts* key holds, see [Snapshot facts keys](Copilot%20Adoption%20Sources%20and%20Outputs%20Reference#snapshot-facts-keys).

### Keep the comparison fair

- **Write the baseline down.** Record the question you're answering, the eligible population, the installed build, the reporting period, any filters, the licence classification and the effective settings. Prefer equal settled periods when recent import lag matters: a rolling period and a past settled range don't have the same population.
- **Check the evidence before you export.** Completed imports, source dates, history coverage, unknown origins and statuses, privacy floors and caps.
- **Note what else changed** during the programme: licence allocations, reorganisations, reporting configuration, prompt-category model or taxonomy changes, and the services made available.
- **Read counts with rates.** A detail list's count can move because of a cap or a change in who exported it (with or without See PII), not because adoption changed. Workbook person sheets are capped at 20,000 rows by default; the aggregates over the scored population aren't.
- **Some figures aren't compared.** The **Leadership comparison** sheet has its own membership-read time, and **Run diagnostics** is operational: neither is in *Snapshot facts* or compared by the script. Prompt categories and DLP governance are separate reports, not part of the workbook.
- **The product keeps imported history, not saved analyses.** Re-exporting an earlier period under a newer build can align the counting rules if the evidence is still there, but department, manager and leadership membership are always today's, and older unpaired agent records can't be reconstructed. A new build can change how usage is counted; that isn't adoption growth.

### Why this is not a pilot/control evaluation

Even if two exports show the same filter and headcount, the people underneath can change. Different filters can share people: a pilot department and the whole tenant are not disjoint. A flat tenant result can hide changes in the pilot and changes in the rest of the tenant; it does not establish an unchanged control.

| What the export contains | What it does not establish |
|---|---|
| *Report* scope text and *Snapshot facts* totals | An immutable participant list, unchanged membership or absence of overlap. Some figures for a narrowed report remain tenant-wide; check the cover sheet. |
| *Licensed users* rows for authorised current-range exports | A stable person identifier: a sign-in name or email can change or be reused. Explicit past ranges omit person lists. The workbook row cap keeps the least-engaged rows, and there is a separate analysis cap. A short list cannot prove who's absent. |
| *Report* source availability, import coverage where reported, and warnings | Complete, comparable observations for every person and outcome in all windows. Report-native prompts and selected-window audit interactions are different measures; neither proves time saved. |

**What to do today:** keep the original baseline and compare equal-length, nonoverlapping, settled windows using the usual two-file procedure for each scope independently. Check the source dates, incomplete-data warnings, caps, and the eligible and observed denominators; leave unknowns unknown. Report only supported scope-level changes, labelled observational. Do not subtract two scope deltas or call a movement an intervention effect. Keep modelled hours separate from observed activity. Keep source files and any roster private, and review any shared aggregate for small groups and for totals or complementary groups that would reveal suppressed values by subtraction.

A future offline evaluation would need a private, approved roster with stable identity keys in a common namespace, fixed pilot and control assignments, and predefined dates, eligibility, outcome and matching rules **before** the intervention. For each window it would then need complete, uncapped evidence of membership and eligibility, proof of which participants' outcomes were measured or missing, comparable source coverage across all four exports, and aggregate disclosure safeguards. Refuse the estimate when those conditions cannot be checked. Even with them, a non-randomised comparison is observational; regression to the mean, other changes and differing trends can still affect it. No participant roster is uploaded to this product for evaluation.

---

## Pairing usage with an employee survey

Usage shows what people did; a survey can explain what they experienced. Low usage alone cannot establish whether someone lacks training, manager support, permission to change their work, or a useful scenario. High usage cannot establish output quality or business value.

**The product does not import survey responses or join them to individual usage.** Keep the survey in your organisation's approved survey system, such as Viva Glint, Viva Pulse or Microsoft Forms, and compare its aggregate results with the adoption workbook outside this product.

### A repeatable comparison

1. Agree the purpose with your privacy and employee-representative teams. Explain what is collected, who can read the results, how long they are retained, and that individual responses will not be matched to Copilot activity. Do not assume a form is anonymous: check its identity-recording settings and reporting access.
2. Pick a small, consistent set of questions. For example, ask whether people know a useful Copilot scenario for their work, receive manager support to try it, can verify its output, and feel able to change a working practice. These are suggested local questions, not the Work Trend Index's validated questionnaire.
3. Record the exact wording, answer scale and survey dates. Ask the same questions before and after an enablement programme. Use a reporting period aligned with the survey's recall period and keep the adoption settings, licence population and report filters comparable.
4. Export the adoption workbook for each period. In the survey tool, export only department-level or other approved aggregate results, with respondent counts and the eligible population. Do not export names, email addresses, identifiers or free-text responses for this comparison.
5. Show a survey cohort only when it has at least **10 respondents**, or the survey tool's stricter minimum. This is guidance for the comparison, not a configurable product setting. Small groups, unusual roles and combinations of filters may still identify people; suppress those results and complementary groups that would reveal them by subtraction.
6. Put the two sources side by side. Keep each denominator visible: survey percentages describe respondents; adoption percentages describe the report's eligible users. Report response rates and changed cohort membership rather than treating the two populations as identical.

| Pattern | What to investigate, not conclude |
|---|---|
| Low usage, low confidence | Whether useful scenarios, access or training are missing |
| Low usage, strong confidence | Whether the work needs Copilot, whether licences cover the right people, and whether the reporting period is representative |
| High usage, weak confidence in output | Verification practices and scenario-specific coaching; volume is not evidence of quality |
| Usage and reported manager support both increase | Whether the programme helped; concurrent changes and response bias still prevent a causal claim |

The [2026 Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization) provides context for organisational readiness and manager support. Its survey-based readiness findings are not interchangeable with this tool's telemetry or a local questionnaire. Do not present a local comparison as the Work Trend Index readiness index, or claim that an adoption-score change proves productivity improved. See [Keep the comparison fair](#keep-the-comparison-fair) for how to keep those boundaries in a baseline and its follow-up. For outcomes such as quality or turnaround, use your organisation's approved operational measures: the product doesn't import them.

---

## The Excel report

The **Excel report** button exports the whole thing: a sheet for each part of the report, with **live, editable Excel charts** bound to the cells — not pictures. You can re-plot, re-theme, and paste them into a board deck. For a past date range, the file has no per-person sheets, and its name and method sheet carry the dates; see [Exports and printing](Copilot%20Adoption%20User%20Guide#exports-and-printing).

| Sheet | Use |
|---|---|
| **Report** | Build, generation date, UTC period, population/filter, data sources and warnings. Read this first |
| **Settings** | Every tuning value used, including reader-entered model assumptions and any customised score values |
| **Snapshot facts** | Stable machine-readable keys, including nested figures, fixed breakdowns and list counts. Blank means unknown. See [Snapshot facts keys](Copilot%20Adoption%20Sources%20and%20Outputs%20Reference#snapshot-facts-keys) |
| **Run diagnostics** | Operational timings/errors for this run; not comparable adoption facts |
| Headline figures, Adoption funnel, Engagement | The executive numbers |
| Weekly trend | Six months of history regardless of the period you chose |
| Departments and apps, Email domains | Segment breakdowns; manager and department agent measures sit with the related tables |
| Agents, Unlicensed usage | The two populations Microsoft cannot show you |
| Enablement plan | The size of each job |
| Licensed users, Licence opportunities | The full lists, auto-filtered |
| Seat holders time saved | The modelled hours seat holders' Copilot actions may be saving, with the credits used and the band and department breakdowns |
| Cowork readiness, Cowork estimate (modelled), Licence estimate (modelled) | Observations/readiness versus separate, labelled hours forecasts; never a combined saving |
| Agent growth | Fixed-horizon 14-window series, unknown-origin gaps and separate billed-agent evidence |
| Leadership comparison | Independently refreshed/suppressed leadership totals; excluded from Snapshot facts |
| How this is calculated | Every formula, and the SKU classification |

The number of sheets is **conditional**, not a fixed twelve: unavailable models and person-level sheets can be omitted. Person sheets require See PII and are not exported for historical ranges. Workbook detail lists are capped (20,000 rows by default); read the cover/truncation notes rather than assuming the whole directory is present.

Store exports as organisational data. A file can retain individual rows, agent names and filter descriptions after the portal session ends; do not post it, or an unreviewed HAR/log capture, in a public issue.

---

**Previous:** [Copilot Adoption Interpretation](Copilot%20Adoption%20Interpretation). Back to the start: [Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide).

**Programme leads' path:** [User guide](Copilot%20Adoption%20User%20Guide) → [Tabs](Copilot%20Adoption%20Tabs) → [Interpretation](Copilot%20Adoption%20Interpretation) → **Reviews and exports**
