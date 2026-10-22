[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Manager Reference**

### 3.8 Do managers use Copilot themselves? (manager modelling)

**Available in 1852.** The 2026 Work Trend Index discusses manager support for AI use. This tool asks a related, telemetry-based question: **do the people who manage Copilot users use it themselves, and how do their teams compare?** It measures an association in imported usage, not Microsoft's survey score or a causal effect.

**Who counts**

- A **direct report** is a licensed user the analysis scored whose account is enabled and whose recorded manager (`users.manager_id`, the *direct* manager only, never the wider hierarchy) is **someone else** with an enabled account.
- A **people manager** is anyone who directly manages at least one such report, **with or without a Copilot seat**. Someone who manages only unlicensed users, or nobody, is not counted, however much they use Copilot.
- **Disabled accounts are left out on both sides**, as in the issue's prototype. A disabled manager's reports are left out too: a departed manager whose team has not been re-parented yet is not a manager who chose not to use Copilot.
- A user recorded as **their own manager** is not their own report. Because only the direct manager is ever read, a management **cycle** (A manages B, B manages A) is just two report lines; nothing recurses.

**A manager's own status**

| Status | Rule |
|---|---|
| **Active** | Any Copilot use in the period. That means either a seat holder whose band is above Dormant (the same rule as the adoption rate), or someone without a seat who appears in the unlicensed Copilot Chat usage |
| **Not active** | The data shows no use: a seat holder at Dormant or Never used, or someone without a seat who is absent from a **complete** unlicensed list |
| **Unknown** | The data cannot say. This covers three cases: a seat holder beyond `maxLicensedUsersScored`; someone without a seat when the unlicensed usage stopped at `maxUnlicensedUsersScored`, failed, or could not run (it needs the Copilot audit import); or an external guest, because the unlicensed usage leaves guests out |

**Unknown is never counted as not active.** Those managers are counted in `managersStatusUnknown`, and their reports in `reportsManagerUnknown`. Both are left out of every rate. Absence from a truncated list proves nothing; presence on one still proves use.

**The figures**

| Snapshot facts key | Meaning |
|---|---|
| `managersActivePct` | Active people managers ÷ people managers whose own use is known (`managersStatusKnown`), × 100. `managersActive` is the numerator |
| `managersStatusUnknown` | People managers whose own use could not be determined |
| `reportsActiveRatePctManagerActive` / `reportsActiveRatePctManagerInactive` | Share of direct reports active in the period, by whether their manager used Copilot. The denominators are `reportsManagerActive` / `reportsManagerInactive` |
| `reportsHabitRatePctManagerActive` / `reportsHabitRatePctManagerInactive` | The same split for the habit rate: reports in the Established band or above, the existing "habit formed" definition |
| `reports…RatePctManager{Active,Inactive}{Licensed,Unlicensed}` | The same comparison within managers who hold a Copilot seat, and within managers who do not. Denominators are `reportsManager{Active,Inactive}{Licensed,Unlicensed}` |
| `reportsWithManager` | All direct reports, including those whose manager is unknown |

The **split by seat** exists because a manager with a seat is more likely both to use Copilot and to lead a team that was given seats. On its own, that would widen the gap. Compare like with like (managers with a seat against managers with a seat) before reading anything into the headline gap.

**Per department**, the same figures are shown for each department in *Adoption by department*, in the same order, so the seat minimum and the top-N cap are inherited. The department is the **report's** own; a manager who leads people in two departments counts in both.

**Aggregates only.** No manager is named anywhere, and the accountability roll-up by direct manager deliberately carries none of this: one row per manager with that manager's own status would disclose one person's use. Small groups are withheld at both levels:

- A figure that depends on managers' own use (including the split counts) needs at least `minSeatsPerSegment` people managers whose use is known.
- Every rate needs at least `minSeatsPerSegment` reports behind it.

A withheld figure is blank, never 0%. The figures are open to every signed-in reader, like every other aggregate on the page.

> **An association, not a cause.** Teams whose manager uses Copilot may differ in function, seniority or seat coverage. The report says the same of its own drivers. This caveat is printed next to the figure on screen and on the workbook's method sheet.

**Where it appears:**

- **Executive view:** one line, with an "i" tip.
- **Analyst view:** the same line plus the seat split, above *Adoption by department*, whose rows gain five columns: managers using Copilot, plus the active and habit rates of reports whose manager does and does not use Copilot.
- **Workbook:** two tables on *Departments and apps*, each headed by the whole population, plus the definitions on *How this is calculated*.
- **Snapshot facts:** the tenant-level keys above. The department list appears there only as `managerModellingByDepartment.count`, because a department name is tenant data and never a key.

**Cost.** None of this adds a query. The licensed-user query carries `u.manager_id` and the manager's `account_enabled` from the manager join it already makes. Measured on a synthetic 200,000-user tenant, logical reads and plan operators were identical with and without the two columns, at both 50,000 and 2,000 seats. The unlicensed usage already carries each user's id. The computation is one dictionary build and one O(n) pass: about 15 ms at the 50,000 + 50,000 row caps, once per analysis and once per filtered view. A filtered view resolves managers against the whole tenant's rows, so a report inside the filter whose manager is outside it is still resolved.

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Period Reference](Copilot%20Adoption%20Period%20Reference) · [Next: Copilot Adoption Agent Measures](Copilot%20Adoption%20Agent%20Measures)
