[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Scoring Reference**

## 3. What the tool measures

### 3.1 Engagement score (0–100)

Each licensed user gets a graded score, because *"did they use Copilot?"* is almost never a yes/no question — someone who opened it twice and someone who lives in it produce the same "active user" count and need opposite responses.

| Component | Default weight | Measures | Default target |
|---|---|---|---|
| **Frequency** | 50% | Distinct days used | 60% of available working days (5-day week) |
| **Depth** | 30% | Interactions per **active** day, downweighted for a small sample | 5 per day; full depth confidence at 3 active days |
| **Breadth** | 20% | Distinct Copilot surfaces used | 3 |

```
frequency = min(1, activeDays / expectedActiveDays)
depth     = min(1, (interactions / activeDays) / depthTarget) x min(1, activeDays / depthMinActiveDays)
breadth   = min(1, appsUsed / breadthTarget)

score = (frequency x 0.5 + depth x 0.3 + breadth x 0.2) / (0.5 + 0.3 + 0.2) x 100
```

When there are no active days, depth is zero and division is not evaluated. `depthMinActiveDays` defaults to **3**: below it the capped component is reduced proportionally, at/above it confidence is one. This does **not** make three days the habitual-user threshold: weighted score/bands still decide that. **1854 exposes this target in the 33-field editor**; 1852 exposed only weights/bands. Formulas here show defaults; always read the effective [Settings](Copilot%20Adoption%20Settings) before comparing scores.

Design decisions worth preserving:

- **Working days, not calendar days.** Against calendar days, someone using Copilot every single working day caps out at ~71% and looks like a partial adopter.
- **Depth is per *active* day.** Otherwise an intermittent-but-intensive user is penalised twice for the same low frequency.
- **Every component is capped at 1 before weighting.** Nothing above target buys extra credit, and no single component can carry a user on its own.
- **The weights are tenant-configurable** (issue #683): an administrator sets whole percentages totalling 100 on **Administration → Copilot Adoption settings**, stored in the CopilotAdoptionSettings partition of the AnalyticsState table. The defaults above are unchanged unless someone saves different values. See [the user guide](Copilot%20Adoption%20Settings#changing-the-score-weights-and-adoption-levels).
- **The weighted sum is divided by the total of the weights.** That is what keeps the result on a 0–100 scale whatever the weights are tuned to — and it is why the UI must quote each weight's *share* of the total rather than the raw weight. Quoting the raw weight is only correct while they happen to add up to 1.
- **"Last *N* days" means exactly *N* distinct calendar dates**, ending today. The window starts at midnight *N−1* days ago, not *N* — starting *N* days back spans *N+1* dates, so a user active every single day would record 29 active days in a "28-day" window while `expectedActiveDays` is derived from 28. The numerator and the denominator have to measure the same window, or the score is inflated for precisely the most engaged users and the dates shown on screen are a day wider than their own label. One definition, `CopilotAdoptionScoring.WindowStartUtc`, sits beside `TargetActiveDays` so the two cannot drift apart. An explicit date range (§3.7) is its own inclusive dates, from midnight UTC on the first to the end of the last.

### 3.2 Engagement bands

| Band | Rule | Meaning |
|---|---|---|
| Champion | score ≥ 75 | Among the deepest users |
| Established | score ≥ 50 | **Habit formed** — this is the "habitual users" line |
| Developing | score ≥ 25 | Habit forming |
| Trialling | score < 25, some activity | Occasional use only |
| **Dormant** | *no* activity this period, but some in the last 365 days | Tried it and stopped |
| **Never used** | no activity at all in the history window | Never started |

The Champion, Established and Developing thresholds (default 75 / 50 / 25) are tenant-configurable by an administrator, with 1 ≤ Developing < Established < Champion ≤ 100 (issue #684). The report, the method text and the Excel export always quote the thresholds actually used.

Users with no activity in the period are **never scored**, because a zero score would put two completely different problems in the same bucket. Dormant + Never used = **reclaimable licences**.

### 3.3 How often people open Copilot (unweighted frequency)

The unweighted counterpart to the bands, and the number a sceptical reader trusts first: **how many days a month does this person actually open Copilot?**

Deliberately *not* labelled "habit" on screen. "Habitual users" in the headline is the **weighted engagement score** — frequency plus depth plus breadth — whereas this card is frequency and nothing else. Using one word for both would put two different methodologies behind the same label, which is exactly the ambiguity the tool exists to remove. The two are meant to be read against each other: a large "Daily" tile with a low habit rate means people open Copilot constantly and do very little with it.

| Bucket | Default range |
|---|---|
| Infrequent | 1–5 active days a month |
| Moderate | 6–10 |
| Frequent | 11–19 |
| Daily | 20+ |

Because the reporting period is adjustable, active days are normalised — and rounded to whole days — before bucketing:

```
daysPerMonth = round(activeDays x 28 / windowDays)
```

Without the normalisation, "11+ active days" would mean a near-daily user over a 28-day period and a once-a-fortnight user over a 180-day one — the same tile silently changing meaning when the reader changed the period drop-down. The rounding is what makes the printed captions ("1–5 active days a month") describe the comparison exactly rather than approximately. Any activity at all rounds up to at least one day, so a single interaction in a 180-day window is Infrequent rather than unbucketed.

Habit percentages are a share of **active** users, not of all licences: someone who never opened Copilot is not an "infrequent" user, they are a reclaimable licence, and merging the two hides the more expensive problem.

### 3.4 Recommended actions

Every licensed user gets **exactly one** action, so the counts sum to the whole licensed population.

Each label names **the step to take**, not the state the user is in. Earlier drafts used "Coach" and "Grow", which read as synonyms unless the reader had memorised the band thresholds — two rows needing genuinely different interventions looked like the same instruction. `CopilotAdoptionTests.EveryActionLabel_IsDistinctAndNamesTheStepToTake` pins this: labels must be unique, multi-word, and never a substring of one another.

| Action | Applies to | Meaning |
|---|---|---|
| Reclaim or onboard | Never used | Licence has produced nothing; confirm it is needed before renewal |
| Win back | Dormant | Ask what stopped; refresh or reassign |
| Build a first habit | Trialling | One repeatable habit in the app they already live in |
| Add a second app | Developing/Established with low breadth | Habit confined to one surface — cheapest remaining gain |
| Deepen to daily use | Developing with adequate breadth | Scenario-based session aimed at their actual job |
| No action needed | Established | Paying for itself |
| Recruit as advocate | Champion | Run a peer session for their department |

**Every row of the enablement plan is a drill-through.** Clicking one opens the *Licensed users* tab pre-filtered to exactly the people that number counted, and its CSV export contains exactly that list. The filter is on the **action code**, not on the band, because an action such as "Add a second app" spans two bands — filtering by band would land the reader on a *different* set of people from the number they just clicked, which is worse than having no link at all.

### 3.5 Licence opportunity ("business case") score

Unlicensed users are scored 0–100 so that **evidence beats inference**:

| Signal | Default weight | Default target | Why |
|---|---|---|---|
| Already using Copilot Chat with no licence | **35** | 20 interactions | The only signal that *proves* demand for Copilot itself |
| Teams collaboration | 25 | 60 messages + meetings | Heavy collaborator |
| Email volume | 20 | 80 sent + read | Heavy correspondent |
| Document work | 20 | 40 files viewed/edited | Heavy document worker |

```
score = copilot x 35 + collab x 25 + email x 20 + documents x 20   (each component capped at 1)
recommended when score >= 50
```

The cap matters: without it a single extremely noisy mailbox would clear the threshold on email alone. Disabled accounts are excluded from candidates — but **kept** in the licensed-user list, because a disabled account still holding a Copilot licence is the clearest reclaim there is.

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Next: Copilot Adoption Time Saved Reference](Copilot%20Adoption%20Time%20Saved%20Reference)
