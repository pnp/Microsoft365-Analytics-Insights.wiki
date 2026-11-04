[Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) → **Copilot Adoption Reviews and Exports**

UI captures use local fictional fixtures. They explain the controls, not a successfully generated production workbook, persisted calculation or causal programme outcome.

### How this is calculated

Every formula, with worked examples and the full list of SKUs that were and were not counted as Copilot licences. Send sceptics here.

Each method is its own expandable section. Below, *How the engagement score is calculated* is expanded to show the weightings, the formula and a worked example:

![How this is calculated, with the engagement score section expanded to show its formula and a worked example](media/copilot-adoption-tab-method.png)

<a id="using-the-upcoming-release-additions"></a>
## Using the Stable 1852 additions

These additions require **Stable build 1852**, not Stable build 1850. Follow [Updating the solution](Updating%20the%20solution) first.

| Find it | What to do | Do not conclude |
|---|---|---|
| **Executive / Analyst view — Microsoft's prompt line** | Read Microsoft's prompt count, average, report date/version and period alongside—not inside—the audit totals | A prompt is an audit interaction, missing values are zero, or filtered reports narrow this tenant-wide line |
| **Executive / Analyst view — managers' own use** | Compare active/inactive managers' teams, including the split by managers' licence status; inspect Unknown and withheld groups | That managers' use caused the difference, or Unknown means inactive |
| **Analyst view — department agent columns** | Use customer-built-agent breadth/depth and independent builder counts to decide where to enable more workflows | That Microsoft/unknown-origin agents were counted, or a builder was identified as the owner of a particular agent |
| **Agents — Type, reach and growth** | Distinguish Origin from Kind; inspect unknown-origin exclusions, departments reached and the closed 28-day growth windows | That raw audit rows equal logical turns, maker testing is adoption, billing is autonomous-run counts, or Microsoft's 15× is your target |
| **Analyst view — leadership comparison** | Ask an administrator to configure a direct-member Entra group, then wait for the importer outcome | That membership is historical, or See PII can override small-cohort/complement suppression |
| **Administration — Copilot Adoption settings** | Change one coherent group of rules at a time, record the settings version, and refresh before comparing. The [33 governed settings](Copilot%20Adoption%20Settings) include weights, bands, engagement targets, habit buckets, opportunity and Cowork decisions, agent thresholds, reclaim grace and the segment minimum | That history windows, row caps, the 28-day habit normalisation, the default time-saved credits or activation windows are editable: they are fixed. (A reader can change time-saved assumptions for their own session only.) |

The **ⓘ** help beside a figure gives its definition, formula, source and coverage. SQL is available in **Analyst view** where offered. Portal labels/help and the built-in guidance titles are translated in English and Spanish; imported names and administrator-authored taxonomy labels are not translated. Workbook methodology and guidance titles remain English.

For enablement, use the action's linked Microsoft resources rather than treating a score as a plan on its own. The guidance catalogue in 1852 adds the [2026 Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization) to **Build a first habit** and **Recruit as advocate**. It is context, not an external score or target applied to your tenant.

Separate optional features live elsewhere: [DLP governance signals](Copilot%20DLP%20and%20Governance#copilot-governance-signals) on DLP impact, [prompt-category mix/trend](Prompt%20Categories) on **Insights → Copilot → Prompt insights**, [delegated billing](Agent%20Costs%20Setup) under Administration, and [Agent 365 catalog](Agent%20365%20Package%20Catalog) under Administration. Prompt categories need interaction history and durable opt-in, **not** the audit toggle; catalog metadata is not billed usage.

---

## Three things people actually use it for

### 1. A licence reclaim review before renewal

1. Set the period to **Last 90 days** — a longer window is fairer before taking a licence away.
2. Note **Reclaimable licences** on **Executive view**: the Certain and Probable [reclaim tiers](Copilot%20Adoption%20Scoring%20Reference#reclaim-tiers). Before acting, confirm import coverage and dates, when each licence was assigned (the grace period counts from when the account was created, not from the licence assignment), and that people on leave or service accounts have a [reclaim exclusion](Copilot%20Adoption%20Settings#excluding-people-from-reclaim).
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

### 3. Proving a programme worked

1. **Before you start**, download the **Excel report** and keep it.
2. Run your programme.
3. Download it again with the **same period length**.
4. Compare the **Report**, **Settings** and **Snapshot facts** sheets. Keep the same build, population/filter and period length; a changed denominator or scoring rule can move a rate without adoption changing.

**Available in 1852:** use [the workbook comparison script](Copilot%20Adoption%20Snapshot%20Comparison#5d-taking-a-baseline-and-comparing-two-exports). It requires Windows PowerShell 5.1 or PowerShell 7, not Excel, and refuses mismatched builds/settings/periods/scopes unless explicitly forced. A blank is unknown, not zero. Leadership comparison is on its own sheet and is not compared by the script.

> **Check the thresholds match.** The tuning is adjustable. If someone changed a band boundary between the two runs, "adoption went up" might just mean the bar moved. Both files record what they used.

> **Forgot the "before" file?** A past date range can recreate it afterwards, for example the calendar quarter before the programme against the one after. It is only as good as the licence history behind it, though: a period before licence history began is approximate, and a past range has no named lists. See [Choosing the reporting period](Copilot%20Adoption%20User%20Guide#choosing-the-reporting-period).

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

The [2026 Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization) provides context for organisational readiness and manager support. Its survey-based readiness findings are not interchangeable with this tool's telemetry or a local questionnaire. Do not present a local comparison as the Work Trend Index readiness index, or claim that an adoption-score change proves productivity improved. See [Work Trend Index → Make the comparison repeatable](WTI%20Outcomes%20and%20Comparisons#make-the-comparison-repeatable) for how to retain those boundaries in an operator's baseline and follow-up.

---

## The Excel report

The **Excel report** button exports the whole thing: a sheet for each part of the report, with **live, editable Excel charts** bound to the cells — not pictures. You can re-plot, re-theme, and paste them into a board deck. For a past date range, the file has no per-person sheets, and its name and method sheet carry the dates; see [Exports and printing](Copilot%20Adoption%20User%20Guide#exports-and-printing).

| Sheet | Use |
|---|---|
| **Report** | Build, generation date, UTC period, population/filter, data sources and warnings. Read this first |
| **Settings** | Every tuning value used, including reader-entered model assumptions and any customised score values |
| **Snapshot facts** | Stable machine-readable keys; 1852 includes nested scalar facts, fixed breakdowns and list counts. Blank means unknown |
| **Run diagnostics** | Operational timings/errors for this run; not comparable adoption facts |
| Headline figures, Adoption funnel, Engagement | The executive numbers |
| Weekly trend | Six months of history regardless of the period you chose |
| Departments and apps, Email domains | Segment breakdowns; manager and department agent measures added in 1852 live with the related tables |
| Agents, Unlicensed usage | The two populations Microsoft cannot show you |
| Enablement plan | The size of each job |
| Licensed users, Licence opportunities | The full lists, auto-filtered |
| Seat holders time saved | The modelled hours seat holders' Copilot actions may be saving, with the credits used and the band and department breakdowns |
| Cowork readiness, Cowork estimate (modelled), Licence estimate (modelled) | Observations/readiness versus separate, labelled hours forecasts; never a combined saving |
| Agent growth | Fixed-horizon 14-window series added in 1852, unknown-origin gaps and separate billed-agent evidence |
| Leadership comparison | Independently refreshed/suppressed leadership totals added in 1852; excluded from Snapshot facts |
| How this is calculated | Every formula, and the SKU classification |

The number of sheets is **conditional**, not a fixed twelve: unavailable models and person-level sheets can be omitted. Person sheets require See PII and are not exported for historical ranges. Workbook detail lists are capped (20,000 rows by default); read the cover/truncation notes rather than assuming the whole directory is present.

Store exports as organisational data. A file can retain individual rows, agent names and filter descriptions after the portal session ends; do not post it, or an unreviewed HAR/log capture, in a public issue.

---

[Return to Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) · [All topics in this guide](Copilot%20Adoption%20User%20Guide#guide-topics)

[Previous: Copilot Adoption Agents Guide](Copilot%20Adoption%20Agents%20Guide) · [Next: Copilot Adoption Settings](Copilot%20Adoption%20Settings)
