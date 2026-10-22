[Work Trend Index](Work%20Trend%20Index) → **WTI Habit and Engagement**

## Is use becoming a habit?

### Pick the population and dates

Open **Copilot Adoption → Executive view**, read the period/source banner, then use **Analyst view** for detail and the **ⓘ** explanation beside each figure.

| Measure | Numerator and denominator | Unit and window | Operator interpretation |
|---|---|---|---|
| **Adoption rate** | Active scored seat holders ÷ all scored seat holders | Percentage in the selected period | Any observed in-period use, not sustained habit |
| **Habit rate** | Scored seat holders in Established or Champion ÷ all scored seat holders | Percentage in the same period | Crossing a weighted engagement threshold, not just opening Copilot frequently |
| **Average adoption score** | Sum of scored seat holders' scores ÷ scored seat holders | Score points, 0–100 | A population average; read its band distribution and coverage too |
| **Unweighted frequency buckets** | Active people in each bucket ÷ active people, separately for licensed/unlicensed use | Distinct UTC active days restated to a 28-day month | Frequency only. Not the denominator of the headline habit rate |

The headline rates divide by **people actually scored**, not purchased seat capacity. The defaults cap licensed-user detail, unlicensed-use detail and licence candidates separately at **50,000 each**. A capped read can therefore report a plausible percentage over only a subset: keep **scored users, seat holders and cap warnings** together. Do not extrapolate that subset to the whole organisation.

For rolling 7/28/90/180-day reports, seat membership is today's. Historical ranges use people with a recorded Copilot-seat assignment overlapping that range and adjust expected active days for held days. Licence history starts at the first completed post-upgrade refresh, not at tenant creation. Earlier ranges can be approximate; current department, manager and account attributes remain current even for historical periods. Named action lists are withheld for past ranges. See [reporting-period guidance](Copilot%20Adoption%20User%20Guide#choosing-the-reporting-period).

### What the engagement score really does

Audit evidence is preferred. Microsoft's licensed-user detail can supply fallback evidence when audit data is absent or has no signal for a person Microsoft reports as active. Its period can differ; the source is recorded. **Fallback prompts are not added to audit interaction totals.** A last-activity date can establish use even when counters are missing; it cannot establish detailed intensity.

With the default rules, the components are:

| Component | Calculation, capped at one | Default assumption |
|---|---|---|
| **Frequency, F** | Active days ÷ expected active days | Expected days = selected days × 5/7 × 60%, with a minimum of one. Early observation/account-age and available historical seat-held days can prorate it |
| **Depth, D** | `min(1, interactions / activeDays / 5) × min(1, activeDays / 3)`; zero when there are no active days | Five interactions per active day earns full intensity credit **only after three active days**. The second factor downweights a one-afternoon experiment |
| **Breadth, B** | Distinct Copilot surfaces used ÷ 3 | Three surfaces earns full breadth credit; this is app/surface breadth, not distinct agents |

```text
score = 100 × (frequencyWeight × F + depthWeight × D + breadthWeight × B)
              / (frequencyWeight + depthWeight + breadthWeight)
```

Default weights are **50% / 30% / 20%**. The working-day denominator is a normalisation assumption, not a calendar of each person's holidays, shifts, part-time work or actual time at work.

| Band | Default rule | Use it for |
|---|---|---|
| Champion | Score at least 75 | Review potential advocates |
| Established | Score at least 50, below Champion | Habitual in this model |
| Developing | Score at least 25, below Established | Broaden/deepen useful scenarios |
| Trialling | Some period use, score below 25 | Build a first repeatable habit |
| Dormant | No period use, but earlier use in the available history | Investigate why use stopped |
| Never used | No use seen in the available history | Check onboarding, source coverage and whether the seat is needed |

**Active means any of Trialling, Developing, Established or Champion. Habitual means Established or Champion.** The prior-use check normally reaches back **365 days**, limited by available retained evidence. Dormant/Never used are absence-of-observed-use classifications, not proof of zero business value or lifetime non-use.

The unweighted buckets use `round(activeDays × 28 / periodDays)`, with any observed use placed at least in the first bucket: **1–5 Infrequent, 6–10 Moderate, 11–19 Frequent, 20+ Daily**. A person can be Daily by frequency but not habitual by weighted score.

**1854 extends the editor to 33 governed fields**, including engagement targets/depth confidence, frequency buckets, reclaim grace and separate Cowork/opportunity decisions. Weight groups total 100 independently; band/habit boundaries are ordered. Segment privacy cannot fall below five. History windows, row caps and activation windows remain fixed/not operational controls. Changing Established changes habit rate; changing weights/targets can move readiness scores without changed use. Record the effective [settings version](Copilot%20Adoption%20Settings) before comparison.

### Turn the finding into an action

Use the **Enablement plan** for the size of each job, then its drill-through to the matching authorised people list. Low frequency suggests finding a useful recurring scenario; adequate frequency but narrow breadth suggests a second app; Champions may be advocates. A score is the evidence for a discussion, not the training plan itself.

In **Unlicensed usage**, frequent Chat use is observed demand. **Licence opportunities** separately combines capped Copilot Chat demand, Teams collaboration, email and document workload: default weights **35/25/20/20**, recommendation at score **50**. That is a licence-case model, not the licensed engagement score or proof that buying a seat will improve output.

Review reclaim exclusions, account/seat tenure uncertainty, source-window mismatch and support needs before any licence action. The solution recommends; it does not buy, revoke licences or change a spending policy.

The action plan in 1852 links the Work Trend Index under **Build a first habit** and **Recruit as advocate**. These links are guidance, not score targets. Built-in link titles use stable translation keys in English/Spanish; tenant data stays unchanged and workbook/source guidance titles remain English.

---

[Return to Work Trend Index](Work%20Trend%20Index) · [All topics in this guide](Work%20Trend%20Index#guide-topics)

[Previous: WTI Evidence and Setup](WTI%20Evidence%20and%20Setup) · [Next: WTI Agents and Leadership](WTI%20Agents%20and%20Leadership)
