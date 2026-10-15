# Copilot Adoption Tool

This page is the **specification** for the Copilot Adoption area of the admin site (`/copilot-adoption`). It is not a how-to — it describes what the tool is *for*, what every figure on it means, and the rules any new feature has to satisfy.

> **Release status:** this reference covers Stable build 1850 plus the **upcoming .NET Framework release**, whose code has not yet reached `main` or a published stable build. Manager modelling, agent breadth/depth/reach and year-on-year growth, Microsoft's tenant prompt line, recursive Snapshot facts and configurable score settings are upcoming features. Existing historical-period and time-saved features are already present in 1850. No new build number is implied.

> **Looking for how to use it?** See the [Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) — walkthroughs, worked scenarios, a glossary, and what each warning means.
>
> **Setting up access?** See [minimum permissions for Copilot Adoption](Copilot%20Adoption%20permissions) for the required runtime grants and optional add-ons.

For a standalone mapping from the research questions to operator actions, denominators, data flows and limitations, see [Work Trend Index](Work%20Trend%20Index). It distinguishes the product's tenant evidence from Microsoft's publisher-wide telemetry and self-reported survey.

> **Use this page whenever the tool is changed.** Every pull request that adds or alters a figure, chart, list or export in this area should be reviewed against the [feature review checklist](#6-feature-review-checklist) at the bottom, and this page should be updated in the same change. If a proposed feature does not fit the purpose below, that is a finding worth raising rather than a reason to quietly widen the scope.

### Contents

- [Purpose](#1-purpose) and [design principles](#2-design-principles)
- [Measures and scoring](#3-what-the-tool-measures), including [historical ranges](#37-the-reporting-period-rolling-windows-and-past-date-ranges)
- Upcoming [manager modelling](#38-do-managers-use-copilot-themselves-manager-modelling) and [agent breadth, depth, builders and reach](#39-agent-breadth-and-depth-builders-and-reach)
- [Data sources](#4-data-sources-and-their-caveats) and upcoming [Microsoft tenant prompt figures](#41-microsofts-tenant-prompt-figures)
- [Screens](#5-the-screens), including upcoming [agent growth](#agent-growth-year-on-year)
- [Workbook](#5b-excel-export--the-point-in-time-snapshot) and [comparison procedure](#5d-taking-a-baseline-and-comparing-two-exports)
- [Reference capability comparison](#5a-capability-coverage-vs-the-ai-in-one-dashboard)
- [Feature review checklist](#6-feature-review-checklist), [known gaps](#7-known-gaps-and-possible-next-steps), [demo data](#8-demo-and-test-data) and [monitoring](#9-monitoring-and-telemetry)

---

## 1. Purpose

The tool answers two spending questions and nothing else:

1. **Who is paying for a Microsoft 365 Copilot licence they are not using?**
2. **Who would benefit from a licence they do not have?**

Everything on the page exists to support one of those two questions, or to justify the numbers that answer them.

The reason the tool exists at all is that Microsoft's own Copilot usage reporting cannot answer either question well:

| Gap in Microsoft's reporting | What this tool does instead |
|---|---|
| "Active user" is a yes/no flag — one interaction in 28 days counts the same as fifty | Grades engagement 0–100 from frequency, depth and breadth, and bands it |
| Covers **licensed users only** | Also counts **unlicensed** Copilot Chat use, which is the strongest evidence of unmet demand there is |
| Unusable when the tenant conceals user information | Audit-derived figures are unaffected; the tool says which source each figure came from |
| No organisational metadata to act on | Joins department, job title, country, manager and account status, and exports the lot to CSV |
| Cannot tell "never started" from "tried it and stopped" | Splits those into **Never used** and **Dormant**, because they need opposite responses |

### Audience

Two readers, in this order:

- **The person who owns the Copilot budget** — needs the headline figures, the funnel and the department breakdown, and needs to be able to defend every one of them in a renewal conversation.
- **The person who runs enablement** — needs the per-user lists, the recommended action for each person, and the CSV to hand to a department lead.

### Non-goals

- **Not** a general Copilot usage report. Prompt content, sentiment, key phrases, agents and credit estimates belong in the **Reports → Copilot** area, not here. If a proposed chart does not change a licence decision or an enablement decision, it does not belong on this page.
- **Not** an employee-performance score. Named lists support licence/enablement decisions. The **Agents** tab's See-PII-gated **Heaviest agent users** ranking is a targeted licence/advocate view, not a claim about productivity or a general fluency leaderboard.
- **Not** a replacement for Microsoft's compliance/audit reporting.

---

## 2. Design principles

These are the rules that make the tool trustworthy. They are the ones most worth checking a new feature against.

### 2.1 Every assertion must explain itself, on the spot

Any figure that makes a claim carries an **information ("i") button** giving:

- **What** it claims, in one sentence;
- **How** it is worked out, in words;
- **The formula**, shown verbatim so it can be checked rather than trusted;
- **The source** import, and any caveat that comes with it.

This is not decoration. Every number here ends up in a licence negotiation or a conversation with a department lead, and the first two questions asked about all of them are *"what exactly does that mean?"* and *"how do you know?"*. A methodology tab alone is not sufficient — by the time the reader has the question they are looking at the number, not at the tab.

**Exception:** figures that are self-defining need no tip. "Adoption by country" is a count of users by their country attribute; there is no hidden judgement in it. "Habitual users" is the opposite — it is a threshold on a weighted score, and is meaningless without its definition.

Rule of thumb: **if the tool applied a threshold, a weight, a normalisation or a classification, it must explain itself.**

### 2.2 Say a thing once

Where an explanation is the same for a whole group of rows, it is stated **once for the group**, not repeated on every row. A "recommended action" column that prints the identical paragraph for every user in a band is a hundred copies of one sentence dressed up as a hundred findings.

The useful form of that information is **the size of each job** — "coach 76 people" is a plan. The per-user list carries a short tag; the meaning sits above the table and on the *Enablement plan* card.

**The CSV is the exception**: it keeps the full sentence on every row, because a spreadsheet gets sorted, filtered and split up, and cannot rely on a legend being nearby.

### 2.3 Never show a percentage without its counts

0% across six licences and 0% across six hundred are the same percentage and completely different decisions. Segment tables always show licences, active, habitual and never-used alongside the rate.

### 2.4 Never claim a metric the data cannot support

- Cowork adoption is only shown when Cowork activity was actually detected — on a tenant that never enabled it, "0%" reads as a failure rather than "not applicable here".
- Segments below the minimum licence count are omitted rather than shown as noise.
- Every missing or degraded import produces an explicit **warning** on the result, not a silently wrong number.
- The **data sources** section names which import supplied each figure and the snapshot date it came from.
- A past date range never names people, because it can only describe them with today's departments, managers and account status (§3.7).

### 2.5 The working is always available

Each chart backed by a query exposes its SQL through the `</> SQL` popover. These numbers get quoted in licence negotiations, so an admin has to be able to verify them independently.

### 2.6 The export must be exactly what is on screen

Filtering, sorting and paging happen server-side against a single cached analysis, and the CSV export takes the identical parameters. A CSV that quietly disagrees with the chart above it is worse than no CSV.

"Exactly what is on screen" means **data fidelity, not layout isomorphism**. The Excel workbook is not a screenshot of the page: it re-lays the same numbers into sheets suited to a spreadsheet, and adds native Excel charts so the recipient can pivot and re-chart them. What it must never do is contain a number the page would not produce for the same filters and period — which is why, for example, the workbook's band percentages divide by the same analysed denominator the on-screen donut uses.

### 2.7 Thresholds are judgement, and must be visible and tunable

Every weight and threshold lives in `CopilotAdoptionOptions`, is unit-testable, and is **returned to the client with the results** so a figure can always be traced back to the rule that produced it. The UI must quote the options it was given, never hard-code a duplicate of them.

> A regression to watch for: because the options object is serialised, every property on it needs its `[JsonProperty]` camelCase name. Without it the whole methodology tab renders `NaN%` and blanks — which is exactly what happened before this was fixed.

### 2.8 Never encode meaning in colour alone

This page's whole audience is people in meetings: it gets projected, printed, and pasted into decks in greyscale. Around one man in twelve cannot reliably separate the red/green ends of the band palette. So every chart that uses colour to carry meaning must carry it a second way as well — a letter, a number, a label, or a separating hairline.

Applied: the intensity bubble chart draws the band initial (C/E/D/T) inside each bubble and repeats the pairing in a legend; the concentration bar numbers its cohorts and separates adjacent slices with a hairline; the band donut and every table label their slices in text.

### 2.9 A named number must be reachable

Any aggregate that names a population ("76 people need a first habit") must be clickable through to that exact population, with the same members. A number the reader has to reconstruct by hand from filters on another tab is an invitation to reconstruct it *wrongly* — and then to quote the wrong one.

The drill-through must filter on the same key the aggregate was grouped by. The enablement plan groups by **action code**, so its drill-through filters by action code; filtering by band instead would look right and land on a different set of people.

### 2.10 Design the empty state

Zero data is a normal state on a freshly installed tenant, not an error. A page that answers it with a grid of "no data" cards reads as broken software, tells the reader nothing about which of several quite different causes applies, and gives them nothing to do next. Every screen that can legitimately have nothing to show needs a written answer to "why is this empty, and what do I do about it?"

### 2.11 Modelled estimates: hours only, never money, never added together

The page carries three modelled estimates, each for a different decision: the **licence estimate** (the time a licence could give back to the people recommended for one), the **Cowork estimate** (the time Cowork could add on top of Copilot) and **time already saved by seat holders** (§3.6). All three follow the same rules:

- **Hours, never money.** No currency, hourly rate, price or value appears on the page, in the API, or in the CSV and Excel exports. Pricing a modelled saving would state a figure the product cannot evidence, and there is no defensible fully-loaded hourly rate to price it with.
- **Never added together.** Each answers a different question, so no figure sums two of them.
- **A range, labelled as modelled, with its working.** Each is a low-to-high range, and the assumptions that produced it are listed on screen and in the workbook. The low end applies a conservative share of every assumption: 50% by default, shared by all three estimates.
- **A reader's own assumptions stay with that reader.** Anyone can replace an assumption for their own browser tab. Nothing is written to the database, so one reader's figures cannot become someone else's report. An Excel export carries the changed figures as query parameters, and the estimate's sheet says they were entered in the portal.

---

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

When there are no active days, depth is zero and the division is not evaluated. `depthMinActiveDays` defaults to **3**: below it, the capped depth component is reduced proportionally; at or above it, the confidence multiplier is one. This does **not** make three active days a habitual-user threshold — the weighted score and engagement bands still decide that. It is an existing calculation rule, not an additional control in the upcoming six-field score-settings editor.

Design decisions worth preserving:

- **Working days, not calendar days.** Against calendar days, someone using Copilot every single working day caps out at ~71% and looks like a partial adopter.
- **Depth is per *active* day.** Otherwise an intermittent-but-intensive user is penalised twice for the same low frequency.
- **Every component is capped at 1 before weighting.** Nothing above target buys extra credit, and no single component can carry a user on its own.
- **The weights are tenant-configurable** (issue #683): an administrator sets whole percentages totalling 100 on **Administration → Copilot Adoption settings**, stored in the CopilotAdoptionSettings partition of the AnalyticsState table. The defaults above are unchanged unless someone saves different values. See [the user guide](Copilot%20Adoption%20User%20Guide#changing-the-score-weights-and-adoption-levels).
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

### 3.6 Time already saved by seat holders (modelled)

*From the next stable release after build 1846.* Answers the question a budget owner asks about the seats already bought: **how much time are they giving back?** It is the only modelled figure about people who already hold a licence, and it follows §2.11: hours only, a range, never added to the licence or Cowork estimate.

It counts the Copilot actions that seat holders took in the period, from the Copilot audit log, and multiplies each by a visible time credit:

```
monthly actions = actions in the period x 28 / days in the period        (for each kind of action)
high (hours a month) = (Outlook x 6 + Word/PowerPoint/Excel x 6 + Teams meetings x 30 + other x 0) / 60
low  (hours a month) = high x 50%
```

| Kind of action | What counts | Default credit | Basis |
|---|---|---|---|
| Outlook | Actions whose app host is exactly Outlook | 6 minutes per action | Microsoft's Copilot assisted-hours credit for email actions ([Viva Insights metrics](https://learn.microsoft.com/en-us/viva/insights/advanced/reference/metrics)) |
| Word, PowerPoint and Excel | Actions whose app host is exactly Word, PowerPoint or Excel | 6 minutes per action | Microsoft's assisted-hours credit for document actions ([Copilot Dashboard](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard#details-on-the-copilot-assisted-hours-metric)) |
| Teams meetings | Each distinct meeting a seat holder used Copilot in, **once per person**, however many prompts | 30 minutes per meeting | Microsoft credits meeting summaries by the meeting's length. The import doesn't reliably carry that, so this is a fixed, visible fallback |
| Copilot Chat and other surfaces | Everything else | 0 minutes | Microsoft has published no per-prompt credit. They are counted and shown as uncredited actions, so the omission is visible |

Rules worth preserving:

- **Meetings take precedence.** An action linked to a meeting is credited only as that meeting, never also as an Outlook, Office or uncredited action.
- **Agents and Cowork are left out entirely.** Cowork has its own estimate.
- **Seat holders scored only from Microsoft's Copilot usage report are left out.** That report has prompt counts but no per-action detail, so they are counted separately as **Excluded users**.
- **Aggregate only.** The estimate is given for the tenant, by engagement band and by department, never per person. Departments with fewer than `MinSeatsPerSegment` (5) seat holders are omitted, and at most `TopSegments` (10) departments are listed, those with the most hours first.
- **The credits are options**, `CopilotSeatOutlookMinutesPerAction`, `CopilotSeatOfficeMinutesPerAction`, `CopilotSeatMeetingMinutesPerAction` and `CopilotSeatUncreditedMinutesPerAction`, returned with the results like every other option (§2.7). The low end uses the shared conservative share (§2.11).
- **Withheld, never guessed.** With no Copilot audit data for the period, the estimate is not assessed. If its query fails or times out, the estimate is not assessed and the analysis is marked incomplete (`FiguresIncomplete`), naming the dataset *seat-holder Copilot time-saved inputs* in the page's incomplete-figures banner. Either way there is no card, no section and no workbook sheet: an empty estimate is never shown as zero hours. A query that succeeds and finds no credited actions is a real zero, and shows 0 hours.

**Where it appears.** A headline card, *Time already saved by seat holders*. For holders of See PII it links to **Review on Licensed users**; for other readers it has no link, because that tab needs See PII. There, the *Seat holders' time saved (modelled)* section shows the range, how many people it covers, the excluded users, the observed actions a month with the credit applied to each, and the department table. Like the rest of that tab, the section needs See PII. The server picks the departments with the default credits, but each department's hours are recomputed from the reader's credits, as the headline and the workbook are. The workbook's *Seat holders time saved* sheet carries the same figures plus the band breakdown, and is included in every workbook, because it is aggregate.

**Reader overrides.** A reader can change any of the four credits for their own browser tab (§2.11). The Excel export then sends only the changed credits as `copilotSeatOutlookMinutesPerAction`, `copilotSeatOfficeMinutesPerAction`, `copilotSeatMeetingMinutesPerAction` and `copilotSeatUncreditedMinutesPerAction`. These are page options, not configuration. The portal and the server both limit them: Outlook to 0–60 minutes, Word/PowerPoint/Excel and meetings to 0–120, and other surfaces to 0–240.

**Cost.** One more query in each analysis, named `SeatHolderTimeSaved` both as a step and as a query in the telemetry (§9). On a synthetic 200,000-user tenant, with 60,000 seat holders and 12 million Copilot interactions, it took about 8 s for a 28-day period and about 43 s for 180 days. That is inside the 90-second per-query limit, but it lengthens the first, uncached load of a long period on a large tenant.

**Past date ranges.** For a past range (§3.7) it counts the actions taken in that range by that range's seat holders, the same population as every other seat figure.

### 3.7 The reporting period: rolling windows and past date ranges

*From the next stable release after build 1846.* The practical side, including the exact warning texts, is in the [user guide](Copilot%20Adoption%20User%20Guide#choosing-the-reporting-period).

There are two kinds of period:

| | Rolling window | Explicit (past) date range |
|---|---|---|
| **Request** | `windowDays` = 7, 28, 90 or 180. Any other value snaps to the nearest | `from` and `to`, both `yyyy-MM-dd`. When present they replace `windowDays` |
| **Dates** | The last *N* calendar dates, ending now (§3.1) | `from` to `to` inclusive, in UTC: 7 to 180 dates, ending no later than yesterday, starting no earlier than 1753-01-01 |
| **Seat holders** | Today's (`user_license_type_lookups`), as before this release | From licence history: everyone holding a Copilot-seat licence type at any point in the range |
| **Named lists** | Shown to holders of See PII | Never shown |

Every endpoint except `availability` accepts `from` and `to`: `summary`, `licence-types`, `sql`, `filters`, `licensed-users`, `opportunities` and `cowork` with their `/export`s, and `export/workbook`. Each period is analysed and cached on its own. A request that breaks a rule is refused with `400`, and the error's `code` (repeated as its `message`) is the translation key the portal shows:

| Code | Refused because |
|---|---|
| `copilotAdoption.error.missingDate` | Only one of `from` and `to` was sent |
| `copilotAdoption.error.invalidDateFormat` | A date is not `yyyy-MM-dd` |
| `copilotAdoption.error.invalidDateRange` | Fewer than 7 or more than 180 dates, or the range ends today or later |
| `copilotAdoption.error.dateTooEarly` | The range starts before 1753-01-01 |

The portal's controls produce both kinds: the **Period** list is rolling; **Last calendar month**, **Last calendar quarter**, the four settled presets and **Custom range** are explicit. A custom range is checked in the browser by the same rules before it is sent.

**One seat population per range.** A past range resolves licence-history availability once, as the first completed licence refresh (`MIN(completed_utc)` of `dbo.license_refresh_runs`), then uses one definition of "seat holder" in every seat-dependent query: licensed users, usage by app, the unlicensed figures (unlicensed means not in that population), licence opportunities, Cowork readiness and credits, and time saved by seat holders (§3.6). Mixing today's holders in one query with history in another would count the same person as licensed in one chart and unlicensed in the next.

- **Overlap.** A history row counts when it overlaps `[from, to + 1 day)`.
- **Held days** are clipped to the range and merged per person across overlapping or consecutive seat licence types, so two SKUs held at once count once. They cap the days a person's expected activity is worked out from: someone who held a seat for 10 days of a 90-day range is expected to be active over those 10 days, not 90.
- **Seeded rows** (`from_source = 0`, written at the first refresh) are treated as held from the range start. A range that starts before history began therefore includes everyone who held a seat at the first refresh, which errs in both directions. Warning `licenceHistoryPartialForRange` carries the history start date.
- **No history.** If the licence-history tables are missing or no refresh has completed yet, the range falls back to today's seat holders, with warning `licenceHistoryUnavailableForRange`.

**Everything else is as of today.** Department, manager, country, office, company, account status and reclaim exclusions are today's values (warning `currentOrgDataForPastRange`). The agent inventory is computed for the same number of days ending now, not for the range (warning `agentInventoryAsOfNow`). Microsoft 365 usage-report evidence for opportunities and Cowork readiness is read for the range's dates only.

**Reclaim acts only on seats that exist today.** A past seat holder who no longer holds a seat gets no reclaim tier; their reason reads *"No reclaim action - this person no longer holds a Copilot licence."* Disabled-account reclaims count only people who still hold a seat. Idle (never used or dormant) former holders are counted in `reclaimSeatsNoLongerHeld`, a fourth reconciliation term: *never used + dormant + disabled-but-active = reclaimable + held back for window mismatch + held back for review or exclusion + no longer hold a seat*.

**A past range never names people.** Its people are described with today's departments, managers and account status, and reclaim and recommendations can only be acted on today, so:

- `licensed-users`, `opportunities` and `cowork`, and their CSV exports, answer `400` with code `copilotAdoption.error.pastRangeNamedListsHidden`, even for See PII;
- the summary drops the manager roll-up, as it does for a reader without See PII;
- the workbook leaves out its per-person sheets, and its cover says *"not included (historical range)"*;
- the portal hides only the person lists (the Licensed users list, Licence opportunities' **Candidates** and Cowork's **People to enable**) and keeps every aggregate section of those tabs. In a list's place, a See PII holder sees the past-range note and a reader without See PII the usual See PII note. Every past range carries warning `pastRangeNamedListsHidden`.

Counts stay.

**Exports.** The workbook is named `copilot-adoption-<from>-to-<to>…-<generated>.xlsx` rather than `copilot-adoption-<N>d…-<generated>.xlsx`, and its method sheet gains a *Reporting period* row stating the UTC dates. A printed page's header labels the period *Custom range* and gives its dates.
### 3.8 Do managers use Copilot themselves? (manager modelling)

**Upcoming release.** The 2026 Work Trend Index discusses manager support for AI use. This tool asks a related, telemetry-based question: **do the people who manage Copilot users use it themselves, and how do their teams compare?** It measures an association in imported usage, not Microsoft's survey score or a causal effect.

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

### 3.9 Agent breadth and depth, builders and reach

**Upcoming release.** Paired audit records count as one turn, and Copilot Studio maker testing is excluded from the agent-use grain. This applies to breadth, depth, reach and the growth series, not just the agent inventory.

Agent adoption grows in two different shapes: **breadth** (agents used in many departments) and **depth** (people relying on many agents in a few). The two call for different programmes — breadth needs reach, depth needs more agents on the workflows people already use — so the tool reports both, tenant-wide and per department, beside who builds agents and how far each agent has spread. Figures, not charts: they are columns of the existing department and agent tables, and tenant-level values on *Snapshot facts*.

**Which agents count.** **Customer-built agents only** — the agents the organisation built itself, which is what the 2026 Work Trend Index counts. Microsoft's own agents are left out by design. Each agent's origin comes from its stored id through the same classifier as the Agents tab's *Type* column (#639), so an agent past the inventory's row cap, or one that has gone quiet since a past period, is still placed. An agent of **unknown origin** is not counted either — the classifier never guesses — and the page and workbook say how many were left out (`agentUnknownOriginAgents`, `agentsInThreeOrMoreDepartmentsUnknownOrigin`), so a reader knows the figures are a floor. The scope is named next to every figure (*Agents counted: customer-built agents only…*) and carried in `agentFiguresScope`. Per-agent reach is shown for every agent in the inventory; only the tenant counts are scoped. If the origins cannot be read, breadth and depth are left blank rather than counted over no agents.

**The population.** Every per-person figure is over the **active Copilot users the audit log can see**: seat holders whose Copilot activity comes from the audit log, plus every unlicensed Copilot Chat user. Seat holders scored from Microsoft's usage report are left out of *both* sides of every ratio, because that report does not say which agents anyone used — counting them would read as "active, and never used an agent".

| Figure | Definition | Where it appears (*Snapshot facts* key) |
|---|---|---|
| **Departments with an agent user** | Departments with at least one person who used an agent in the period ÷ departments counted. A department is counted when it has at least `minSeatsPerSegment` Copilot seat holders or that many active unlicensed users — the rule that gives it a row in the department table. People with no department are not a department | Department card, workbook (`agentBreadthDepartmentsWithAgentUsers` ÷ `agentBreadthDepartments` = `agentBreadthDepartmentPct`) |
| **Active users who used an agent** | People who used at least one customer-built agent ÷ active users, as defined above | Department card and the table's *Using customer-built agents* column (`agentBreadthAgentUsers` ÷ `agentActiveUsers` = `agentBreadthUserPct`) |
| **Distinct agents per 100 active users** | Distinct customer-built agents those people used × 100 ÷ active users | Department card and table (`agentDepthDistinctAgents`, `agentDepthAgentsPer100ActiveUsers`) |
| **Interactions per active agent** | Their interactions with those agents ÷ distinct agents | Department card and table (`agentDepthInteractions`, `agentDepthInteractionsPerActiveAgent`) |
| **Agent builders** | People who created, published or shared a Copilot Studio agent in the period — Microsoft's authoring operations `BotCreate`, `BotUpdateOperation-BotPublish` and `BotUpdateOperation-BotShare` from the Power Platform audit feed. Editing a topic, component or setting does not count | Department card and table's *Agent builders* column (`agentBuilders`) |
| **Reach** (per agent) | Departments with at least one of its users in the period; its **home department** — the one most of its users are in (ties go to more interactions, then alphabetical order); and its **home share** — the share of its users in that department. A low home share means a local win that has spread | Agents tab inventory, workbook *Agents* sheet |
| **Agents used in 3 or more departments** | Customer-built inventory agents with reach of three departments or more; agents of unknown origin with that reach are counted separately | Department card, workbook (`agentsInThreeOrMoreDepartments`, `agentsInThreeOrMoreDepartmentsUnknownOrigin`) |

**Privacy.** Department rows below `minSeatsPerSegment` are suppressed as everywhere else, but their people still count in the tenant totals. An agent's home department is **named only when at least `minSeatsPerSegment` of its users are in it**; below that the share is still shown, because a share names nobody. Builders are only ever a count — no endpoint, export or telemetry event names one. Department names are tenant data: shown as stored, never translated, never a *Snapshot facts* key.

**Builders are not matched to the agents they built.** Copilot Studio identifies an agent by its bot id; the Copilot interaction log identifies it differently, and nothing proves the two identifiers equal (the same reason the agent-cost import keeps the licensing API's agent id unjoined). So builders are shown **beside** agent use, and the report does not say who built which agent.

**A quiet selected period does not hide builders.** Their authoring feed is checked independently of Copilot interaction activity. Available create/publish/share evidence can still produce a builder count when there are no selected-period Copilot interactions. That does not make unavailable selected-period reach or depth a measured zero.

**"Not measured" is not zero.** Each figure is blank when it could not be measured: the query failed, the agents' origins could not be read, the period has more than 1,000,000 agent–person combinations (a warning says the figures were withheld rather than computed from part of the data), or — for builders — no Copilot Studio authoring event has ever been imported, so a tenant without the Power Platform audit feed does not read as "nobody builds agents".

**Filtered views and past periods.** Breadth, depth and builders are narrowed to the people a filtered view selects, like every other per-person figure. Reach belongs to the agent inventory, so — like the inventory — it stays tenant-wide in a filtered view and, for a past period, describes the latest period.

**Cost.** One grouped pass over the period's Copilot interactions (`IX_copilot_chats_time_stamp_user_id` range seek, one row per agent–person pair, department ids from `users`), plus the Copilot Studio authoring events for builders; no new index. Measured on a synthetic 200,000-user tenant: 28 days, 10,896 logical reads and ~0.4 s including reading 250,000 pairs; 90 days, 32,637 reads and ~1.1 s for 683,000 pairs — the same reads as the existing *agent use by department* query. The builders query read 1,572 / 3,971 pages (28 / 90 days) on 3 million audit events.


---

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

*From the next stable release after build 1846.* Every Cowork figure comes from **Cowork interactions in the Copilot audit log**, and is labelled as interactions, never as tasks. Microsoft's per-user Cowork usage report exists only as a page in the Microsoft 365 admin centre (**Copilot → Cowork → Usage**) with a CSV export. Microsoft Graph has no function for it, so the product doesn't import it. Where an admin can read a figure from that report themselves, the page names it and says the product doesn't import it.

Builds from Stable 1833 to 1846 tried to import the report from a Graph function that doesn't exist (see [Known issues](Known%20Issues#daily-graphhttp-400-exceptions-for-getmicrosoft365copilotcoworkusageuserdetail)). No tenant ever received a row from it, so every Cowork figure ever shown was already audit-derived, and no real figure changes. Everything that only the report could have supplied is removed:

- Cowork task counts, the scheduled versus user-initiated split, and the automation ratio;
- 7-day retention, report active days and report last activity;
- credits per Cowork task, the report's snapshot date and period, and the matching CSV columns and workbook rows;
- in the Cowork time-saved model, the "tasks already running" row and the minutes-per-task input. Everyone in the estimate, including people already using Cowork, is modelled from the work they already do by hand.

Cowork readiness is audit-only too. A person has used Cowork when the audit log shows at least one Cowork interaction, and is established when those interactions fall on at least `CoworkRegularMinActiveDays` (3) active days.

**API change.** The Copilot Adoption API's JSON no longer contains these 22 properties. None was added or renamed:

`coworkAutomationRatioPct`, `coworkCreditsPerTask`, `coworkMinutesSavedPerTask`, `coworkReportActiveDays`, `coworkReportLastActivityDate`, `coworkReportRetainedUser`, `coworkReportRetainedUsers`, `coworkReportRetentionPct`, `coworkReportScheduledTasks`, `coworkReportTotalTasks`, `coworkReportUserInitiatedTasks`, `coworkReportUsers`, `coworkTasks`, `coworkTasksPerActiveUser`, `coworkTaskUsers`, `coworkUsageReportAvailable`, `coworkUsageReportDate`, `coworkUsageReportPeriodDays`, `observedCoworkTasks`, `observedTaskRateUsers`, `observedTasksPerPersonPerMonth` and `projectedCoworkUsers`.

`coworkAuditUsers` stays, and always equals `coworkUsers`. An old workbook link that still carries a `coworkMinutesSavedPerTask` parameter has it ignored.
### 4.1 Microsoft's tenant prompt figures

**Upcoming release.** These are Microsoft's published figures in their own unit and period, not a replacement denominator for audit-derived adoption.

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

## 5. The screens

### Overview

The Overview is ordered by **the questions a budget owner asks, in the order they ask them**, and split into four numbered sections so a long page still reads as an argument rather than a wall of cards. An earlier draft ran seventeen cards in the order they happened to be built, which buried "adoption by department" — the *who do I talk to* card — near the bottom.

**1. Where you stand** — the headline position.

| Element | Answers |
|---|---|
| Headline figures | Licences, adoption rate, habitual users, reclaimable licences, average/median engagement, unlicensed use, recommended candidates |
| Microsoft's usage report line | Microsoft's own tenant prompts submitted and prompts per active user, with the report's period and date — beside the audit figures, never added to them (§4.1) |
| Gauges | Adoption rate and habit rate against the judgement scale, side by side — the *gap between them* is the finding |
| **Adoption funnel** | Where in *licensed → ever used → active → habitual → champion* the biggest drop is |

> **The last funnel step is not a loss.** Each stage prints the count that did not reach it from the stage immediately above. For the middle steps that is a genuine drop-off and is shown in red. For the **final** step it is not: everyone who reaches *Habitual* has, by this tool's own definition, formed a habit — §3.2 calls that "habit formed" and the action catalogue marks it "no action needed / paying for itself". *Champion* is a top tier, not a target for the whole population, so flagging those users in red as "lost" would contradict the tool's own advice and point enablement budget at the people already succeeding. That step therefore reads "*N* not yet Champions" in neutral grey and should be read as the size of the advocate pool. Every figure on the right of the funnel carries a hover explanation.

**2. What to do next** — the work this creates.

| Element | Answers |
|---|---|
| **Enablement plan** | How many people need each action — the size of each job. Every row drills through to the people in it |
| Adoption by department | The running order for an enablement plan |
| Where the unmet demand is | Departments that could be rebalanced rather than bought for |

**3. How Copilot is being used** — the evidence behind those recommendations.

| Element | Answers |
|---|---|
| **How often people open Copilot** | Unweighted frequency: days a month, no scoring |
| **Engagement mix** donut | The whole licensed population in six mutually exclusive bands |
| **Where Copilot is used** treemap | Which surfaces carry the traffic, and which are unused |
| **The shape of adoption** | Where the typical user differs from the best ones, on frequency/depth/breadth |
| **Usage frequency and intensity** bubble chart | Which departments are frequent-but-shallow vs deep-but-occasional |
| **Usage concentration** | Whether adoption is broad or carried by a top decile |
| Who is doing the Copilot work | Licensed against unlicensed share of total volume |
| **What Copilot is working on** | Which kinds of tenant content Copilot grounded its answers in |

**4. Trend and wider reach** — direction of travel.

| Element | Answers |
|---|---|
| **Weekly active users** trend | Whether an enablement programme is working, across all three populations |
| **Weekly Copilot volume** trend | Interaction volume, licensed against unlicensed — headcount can flatten while volume climbs |
| **Licensed and unlicensed side by side** | Departments with idle licences *and* heavy unlicensed use — a reallocation, not a purchase. In the upcoming release it also carries each department's agent breadth, depth and builders, with the tenant-wide figures above the table (§3.9) |
| Adoption by country | The same measures for organisations that run enablement regionally |

**First-run state.** When the analysis completes and finds zero Copilot licences, the Overview is replaced by a designed empty state rather than seventeen cards each saying "no data" — which reads as a broken page rather than an unfinished import. It names the three usual causes in the order they are worth checking (licence import not run yet; a Copilot SKU this build does not recognise; the tenant genuinely holds no licences) and, when unlicensed Copilot activity *was* found, says so, because that combination almost always means the licence import is incomplete.

### Licensed users

Per-user list with server-side search, band / **recommended-action** / department filters, "Cowork users only", "Disabled accounts only", sorting and CSV export. Carries a short action tag per row with the meanings stated once above the table. The action filter is what the enablement-plan drill-through sets, and it is a normal, visible, reversible filter — arriving here from a click never leaves the reader on a filtered list with no way to see how they got there.

Above the list sits *Seat holders' time saved (modelled)*: see §3.6.

### Unlicensed usage

Unlicensed Copilot Chat as a population in its own right — headline users/interactions/habitual count, its own habit strip using identical rules to the licensed one, usage by app, and usage by department. This is the one Copilot population Microsoft's own reporting cannot see at all.

### Agents

The Copilot agent estate: active/known/custom counts, most-used and most-versatile agent, an inventory-health donut, a treemap of interactions per agent, agent usage by department, and the full inventory table with a **Keep / Review / Retire / New** verdict and a stated reason for each agent. The upcoming release adds **reach**: departments reached and the home department's share of users (§3.9).

#### Agent growth, year on year

**Upcoming release.** One line under the agent headline figures compares use in the most recent closed 28-day window with the window 364 days earlier, with a sparkline of the windows between. This compares the organisation **with itself**, not with a Microsoft growth target.

Coverage is not identical to the Work Trend Index: this tool counts recognised customer-built agents in its audit evidence, leaves unknown origins out, and keeps billed-agent evidence separate. Microsoft's telemetry includes platforms and autonomous runs this importer cannot fully observe.

The series checks **settled audit history independently of the selected reporting period**. A quiet selected window does not hide growth evidence in its own fixed horizon. A never-imported feed, an uncovered window or a failed source read still leaves the relevant figures blank or incomplete, not measured zero; the existing inventory scope is unchanged.

| | |
|---|---|
| **Windows** | 14 consecutive, closed windows of 28 whole UTC days, most recent first. They end on the **last settled day**: today less `usageReportLagDays` (default 3), the margin the report already gives Microsoft's usage reports, because Copilot audit events arrive 2–3 days in arrears and Copilot Studio billing is re-read by the importer for a week. Window 13 starts exactly 364 days before window 0, so the two cover the same weekdays a year apart, and window 0 against window 13 is the year-on-year change. The series always ends at the last settled day before the analysis ran, whatever reporting period is selected, like the agent inventory |
| **Per window** | *Active agents*: agents with at least one day of user-initiated use in the window, the report's definition. *Agent users*: distinct people. *Agent interactions*. *Interactions per agent user*. Beside them, *agents of unknown origin, not counted* (see below) |
| **Which agents** | **Customer-built agents only**, the report's scope, as the agent-origin classifier (#639) decides it: the same classifier behind the *Type* column of the agent inventory. Agents Microsoft ships, such as Cowork, are left out. Agents whose origin the audit log does not reveal (SharePoint agents, `BuiltIn_*` ids and other shapes the classifier will not guess at) are left out too, and **counted separately** in each window as *agents of unknown origin, not counted*, so the gap is visible: the figures are a floor by that much. An interaction counts when the Copilot audit log attributes it to a counted agent and to a person, licensed and unlicensed users alike. The page, the workbook and *Snapshot facts* (`agentGrowthScope`) all name the scope |
| **Not measured is not zero** | A window is measured only when the Copilot audit log holds an interaction inside it **and** its history reaches back to the window's first day. Otherwise every figure is blank: a dash on screen, an empty cell in Excel. A window the import did not cover would otherwise read as "nobody used an agent", and in the year-ago window that is the denominator of any growth ratio. On a tenant whose Copilot audit history is younger than 392 days, the year-ago window stays blank until the history is long enough |
| **Autonomous runs** | A **separate, labelled** figure that is never added to active agents: *agents billed in Copilot Studio*, the Copilot Studio agents with billed consumption in the window, from the agent-cost billing import (`copilot_studio_credit_daily`; see [Agent costs](Agent%20Costs)). The audit log records user-initiated use only, so an agent that runs on its own shows up in billing and not in the audit log. Billing also covers conversations, so this is evidence that agents ran, not a count of autonomous runs, and its agent ids are the licensing API's, so the two figures cannot be matched agent for agent. A window the billing import holds no rows for is blank |
| **Cowork scheduled tasks** | **Not counted.** They would be the other evidence of autonomous runs, but the table meant to hold them (`cowork_usage_user_activity_log`) has never been written: Microsoft reports Cowork tasks only in its Cowork usage report in the Microsoft 365 admin centre (Copilot > Cowork > Usage), which this product does not import (#692) |
| **The caveat, on screen** | This compares the organisation with itself. The report's **15x** is year-on-year growth in active agents across Microsoft's whole customer base. It is not a target, and not a benchmark for one organisation (#547) |

**Where it lands.** The Agents tab (one line, with the SQL behind both figures); an **Agent growth** sheet in the Excel export (all fourteen windows, oldest first, with a live line chart, the sources and the caveat); the definitions on *How this is calculated*; and fixed keys for windows 0 and 13 on *Snapshot facts*: `agentGrowthActiveAgentsWindow0` and `agentGrowthActiveAgentsWindow13`, the same pair for `UnknownOriginAgents`, `AgentUsers`, `Interactions`, `InteractionsPerAgentUser` and `CopilotStudioBilledAgents`, plus `agentGrowthScope` and `agentGrowthSettledThroughUtc`. Each is blank, never zero, when its window was not measured.

> **⚠️ Keep a year of Copilot interactions, or the series goes blank.** Nothing about the series is stored (#605). Every run recomputes it from the raw Copilot interactions (`dbo.copilot_chats`) and Copilot Studio billing rows (`dbo.copilot_studio_credit_daily`), so it reaches back only as far as the database keeps those rows. [`Clean Old Data Data.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/main/src/Clean%20Old%20Data%20Data.sql) keeps **one month**: applied to Copilot interactions, it destroys the series, leaving windows 1–13 blank and year-on-year comparison impossible until a year of data has built up again. As shipped, the script cleans the audit *metadata* tables (`event_meta_*`) and the usage-report tables, but **not** `copilot_chats` or `copilot_studio_credit_daily`, so it leaves this series intact. Keep it that way. If you extend the script, or shorten retention of Copilot data any other way, keep at least **392 days** (14 × 28) of both tables, and export the workbook first: its *Snapshot facts* sheet is the only baseline that survives.

**Cost at 200,000 users.** Measured on a synthetic 200k-user tenant (9.6M Copilot interactions over 400 days, 3.1M of them with an agent, 90,000 Copilot users, 2,000 agents of mixed origin) against the real query, nine warm runs, cold run discarded, `OPTION (RECOMPILE)`. The series is one range seek on `IX_copilot_chats_time_stamp_user_id`, collapsed once to (window, agent, person) in a temp table. Which agents count is decided in C# by the agent-origin classifier and sent to SQL Server as two JSON lists of agent ids, so the query text never changes with the size of the agent table. The issue's prototype asked for two `COUNT(DISTINCT ...)` in one grouping, which spools:

| Query | Span | Logical reads | Elapsed (median) |
|---|---|---|---|
| As shipped, customer-built agents | 28 days | 10,156 | 0.75 s |
| | 364 days | 75,382 | 3.9 s |
| | **392 days (the series)** | **77,953** | **4.0 s** |
| As shipped, every agent counted | 392 days | 79,028 | 4.8 s |
| Prototype in #645 (every agent) | 28 days | 1,236,303 | 0.6 s |
| | 364 days | 9,114,809 | 5.3 s |
| | 392 days | 9,297,683 | 5.3 s |
| Billing evidence | 392 days | 14,836 | 0.1 s |

Counting every agent, the shipped query and the prototype return the same figures for every window. At the span that ships, the shipped shape reads about 118 times less and is faster. At 28 days the prototype is about 0.15 s faster, because the temp table is a fixed cost, but it reads over 100 times more. A 50,000-agent list of agents of unknown origin adds about 0.15 s. The step runs beside the inventory rather than after it, and it is far inside the 90-second per-query budget. No schema change.

### Licence opportunities

Ranked unlicensed candidates with their four component scores and a per-user justification safe to paste into a licence request. Unlike the licensed list, the justification genuinely **differs per row** — no two candidates reach the same score by the same route — so it stays a per-row column.

### How this is calculated

The full methodology: engagement score with a worked example, bands and habit buckets, action selection, the opportunity score, agent verdicts, agent breadth, depth, builders and reach, and usage concentration, data sources with their snapshot dates, and the complete SKU classification table.

---

## 5b. Excel export — the point-in-time snapshot

A **Excel report** button in the page header exports the whole report as a single `.xlsx`: a sheet for each part of the page, covering every figure, table and chart on it, with **native, live Excel charts** bound to the cells rather than pasted-in pictures.

This is not "download the data" — the CSV exports already do that per list. It exists for a specific job: **comparing before and after an enablement programme.** A screenshot of a dashboard cannot be compared with another screenshot six months later — the numbers cannot be subtracted, and nobody can tell what period or thresholds either was run with. The workbook records both. A past date range (§3.7) can also produce the "before" file afterwards, without its per-person sheets.

| Sheet | Contents |
|---|---|
| **Report** | Run metadata, period covered, which imports supplied data, **every threshold used**, and any warnings |
| Headline figures | The population figures and rates, with a chart |
| Adoption funnel | Each stage with its conversion from the stage above |
| Engagement | Band mix (doughnut), habit buckets (column), score profile, usage concentration (pie) |
| Weekly trend | Six months of weekly data, with an active-users line chart and a stacked-area volume chart |
| Departments and apps | Adoption by department and country, frequency/intensity, licensed vs unlicensed with agent breadth, depth and builders per department, usage by app, resource types |
| Agents | Estate figures, health doughnut, and the full inventory with verdict, reason and reach across departments |
| Agent growth | The 14 closed 28-day windows of the year-on-year agent growth series, oldest first, with the agents of unknown origin it leaves out, a live chart, the separate Copilot Studio billing evidence, the sources and the caveat. Written only when the series was computed |
| Unlicensed usage | Headline figures, habit buckets, usage by app and department |
| Enablement plan | Each action with how many people need it |
| Licensed users | Per-user list, auto-filtered and frozen |
| Seat holders time saved | Time already saved by seat holders (§3.6): actions, credits, the hours range, and the band and department breakdowns, with its assumptions |
| Licence opportunities | Ranked candidates with their justifications |
| How this is calculated | Every formula written out, plus the SKU classification table |

**Design decisions worth preserving:**

- **The Report sheet records the thresholds, not just the numbers.** Two snapshots are only comparable if both were scored by the same rules — the tuning is adjustable, so without this "adoption went up" could turn out to mean "the bar moved". The workbook's methodology sheet says so explicitly.
- **Charts are native and bound to ranges**, so a reader can re-plot, re-theme, or copy them into a board deck. Pictures would make the file a dead end.
- **Written with zero new dependencies.** The `.xlsx` is produced by `Common.Entities.Xlsx`, a small hand-rolled OpenXML writer over `System.IO.Compression`. EPPlus 5+ is commercially licensed, and any third-party library would have meant binding-redirect changes across several projects — see the NuGet rules in the engineering notes.
- **Built from the same cached analysis that renders the page**, so the workbook can never quietly disagree with the screen it was downloaded from.

**Upcoming optional leadership failure handling:** the independently refreshed comparison has one ten-second storage-read deadline. A timeout or unreadable state produces `unavailable` / `stateUnavailable` with comparison figures withheld, not a failed completed tenant summary or workbook. Request cancellation still propagates. By contrast, mandatory score-settings failure refuses the report with **503** / `copilotAdoptionSettingsUnavailable`. See [leadership availability](Copilot%20Adoption%20Leadership%20Comparison#when-the-comparison-is-hidden) and [score-settings safeguards](Configuration%20Reference#copilot-adoption-tenant-settings-upcoming); neither behaviour changes metric formulas.

Because the writer is hand-rolled, `CopilotAdoptionWorkbookTests` generates a real workbook from synthetic data on every build and asserts that it is a valid OPC package, that every part is well-formed XML, that no relationship is broken, that the charts reference cell ranges, that Greek text and ampersands survive, and that numbers are written invariantly even under a `de-DE` culture. A malformed part reaches a customer as "Excel found unreadable content" with no indication of the cause, so this is not optional coverage.

---

## 5a. Capability coverage vs the AI-in-One Dashboard

[microsoft/AI-in-One-Dashboard](https://github.com/microsoft/AI-in-One-Dashboard) is a Power BI template (`.pbit`) over pre-processed rollup files produced from Purview audit + Entra/MAC exports by [PAX](https://github.com/microsoft/PAX) (Portable Audit eXporter). It is the closest comparable tool, and several ideas here came from it. This table records what we cover, so a future change cannot silently regress a capability.

> Worth knowing when comparing: Microsoft label it an **experimental template** and state that Purview audit logs are "not intended to serve as the sole source of truth for licensing or full-fidelity reporting". Our licensed population comes from the imported licence assignments rather than inferred from audit activity, and the SKU classification is listed on the page.

| AI-in-One page / capability | Here |
|---|---|
| M365 Copilot — usage trends (active users, actions, actions per user) | ✅ Weekly active users + weekly volume trend |
| M365 Copilot — leaderboard by organisation | ✅ Adoption by department + combined leaderboard |
| M365 Copilot — habit formation (Infrequent/Moderate/Frequent/Daily + donut) | ✅ Habit strip + engagement-mix donut |
| Copilot adoption thresholds / usage-rank cohorts | ✅ Usage concentration (percentile cohorts) |
| Unlicensed Copilot Chat — usage trends | ✅ Unlicensed series on both trend charts |
| Unlicensed Copilot Chat — leaderboard | ✅ Unlicensed usage by department + combined leaderboard |
| Unlicensed Copilot Chat — habit formation | ✅ Unlicensed habit strip, identical rules to licensed |
| Unlicensed Copilot Chat — usage by application | ✅ Unlicensed usage-by-app treemap |
| Copilot (Unlicensed) — licence prioritisation matrix | ✅ **Exceeded** — a per-user scored candidate list with a written justification, rather than a department quadrant |
| Copilot overall — combined trends (three populations) | ✅ Licensed / unlicensed / agent-user series on one chart |
| Copilot overall — combined leaderboard (licensed vs unlicensed, % using agents) | ✅ Licensed-and-unlicensed side-by-side table |
| Usage frequency and intensity scatter | ✅ Frequency-vs-intensity bubble chart |
| Top resource types by user activity | ✅ "What Copilot is working on" |
| Agents — usage trends | ✅ Agent-user trend series + agent usage by department |
| Agents — leaderboard (users, actions, actions per user, type) | ✅ Agent inventory table |
| Agents — health check (Keep / Review / Retire / New) | ✅ With a stated reason per agent |
| Agents — most popular / most versatile | ✅ |
| Agents — habit formation | 🟡 Partial — agent users are counted, not bucketed separately |
| Agents — creator, description, Agent 365 metadata | ❌ Not in our Copilot audit import |
| Agents — AI-generated "use cases" narrative | ❌ Deliberately not copied |
| General named-user fluency leaderboard | ❌ Not implemented; the targeted See-PII-gated agent-use ranking is a separate licence/advocate view |
| Export to Excel with charts | ✅ **Not in AI-in-One** — it *is* Power BI, so its equivalent is a `.pbix` needing Power BI Desktop and the PAX pipeline |

**Visual vocabulary.** AI-in-One is a Power BI report and gets its chart library free. This tool draws everything as dependency-free SVG, so each visual is a deliberate choice rather than a drag-and-drop. The set is: **arc gauges** (headline rates), a **tapering funnel** (not bars), **doughnuts** (engagement mix, agent health, habit split), a **squarified treemap** (usage by app and by agent), a **radar** (the frequency/depth/breadth profile, tenant vs its own Champions), a **bubble scatter with median quadrant lines** (frequency vs intensity), a **stacked area** (population composition over time), **lines** (weekly trends), **gradient bars** (categorical breakdowns), **conditional-shaded matrices** (leaderboards), and **stacked share bars** (usage concentration).

Two of those have no AI-in-One equivalent at all — the **radar profile** and the **arc gauges** — and the funnel, the concentration bar and the quadrant lines are ours as well.

**What we deliberately do not copy**

- **The AI-generated narrative page.** It needs an LLM call over tenant data and produces prose that reads authoritatively while being unverifiable — the exact opposite of design principle 2.1. Every assertion here has a stated formula behind it.
- **A general employee/fluency leaderboard.** Do not confuse that with the Agents tab's authorised named usage ranking; its purpose is licence/advocate review, not performance measurement.

**Where this tool goes further:** the graded engagement score and bands (AI-in-One uses raw active-day buckets only), the adoption funnel, per-user recommended actions and the aggregated enablement plan, per-user licence justifications, the SKU classification table, SQL popovers on every query, the methodology tab, and CSV export of both user lists.

---

## 5d. Taking a baseline and comparing two exports

The portal does not save a baseline or a previous analysis. It does keep imported history, so a retained past range can be analysed again; that is not a saved point-in-time result. Keep an exported workbook as the baseline.

**Upcoming release:** recursive **Snapshot facts** and [`Compare-CopilotAdoptionWorkbooks.ps1`](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/dev/scripts/CopilotAdoption/Compare-CopilotAdoptionWorkbooks.ps1) support a mechanical comparison after checking comparability. The script is currently on `dev`; after publication, use the script and exports from the matching released build.

### The procedure

1. **Use a 28-day period.** Choose **28 days** on the Copilot Adoption page, and use the same length for every export you will compare. It matches Microsoft's own D28 usage reports, and many figures are totals over the period, so files with different period lengths can't be compared.
2. **Export at the start.** Select **Excel report** before the programme starts, and keep the file. That file *is* the baseline: nothing in the product remembers it.
3. **Export again later**, for example after 90 days, for the same population (the same email domain and people filters, or none) and without changing any setting in between.
4. **Run the script on the two files.** It runs in Windows PowerShell 5.1 or PowerShell 7 and needs no modules and no Excel:

   ```powershell
   .\Compare-CopilotAdoptionWorkbooks.ps1 -Before .\copilot-adoption-28d-2026-01-05.xlsx -After .\copilot-adoption-28d-2026-04-05.xlsx
   ```

   For a board pack, write a CSV instead. It is UTF-8 with a byte-order mark, so Excel opens non-Latin text correctly:

   ```powershell
   .\Compare-CopilotAdoptionWorkbooks.ps1 -Before .\copilot-adoption-28d-2026-01-05.xlsx -After .\copilot-adoption-28d-2026-04-05.xlsx -Format Csv -OutFile .\copilot-adoption-change.csv
   ```

   Windows blocks a script downloaded from the internet under the `RemoteSigned` execution policy. Read it, then run `Unblock-File .\Compare-CopilotAdoptionWorkbooks.ps1`.
5. **Don't run `Clean Old Data Data.sql` if you want history for a year-long comparison.** The script is run by hand and keeps only one month: it deletes older Microsoft 365 usage reports, Microsoft's Copilot usage report and the Copilot interaction history, all of which this tool reads. Once it has run, an earlier period can't be exported again. You need to do exactly that when the product has been upgraded between your two exports (see below), so your exported files become the only record.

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

It also prints **cautions** that don't stop the comparison: one file exported with the See PII permission and the other without it (the row counts of lists that name people differ for that reason alone), a file whose figures are incomplete because a query failed, and two files given the wrong way round.

### What the script reports

Every *Snapshot facts* key whose value changed, with the value before, the value after and the change: a difference for numbers, and a number of days for dates. `-IncludeUnchanged` lists every key. A note marks a key that is:

- **added in a later build**: only the later file has it, so the earlier export has no value for it. This is a product change, not a failure;
- **removed in the later build**: only the earlier file has it;
- **blank in one file**: the figure was unknown when that file was produced. A blank is never read as zero, so no change is calculated.

The script reads only the *Report* sheet's header, *Snapshot facts* and *Settings*. It never reads *Run diagnostics*, whose keys depend on which steps of the run reported. Exit codes: **0** the comparison was produced, **1** the files aren't comparable, **2** a file couldn't be read or isn't a Copilot Adoption workbook. `Get-Help .\Compare-CopilotAdoptionWorkbooks.ps1 -Full` describes every parameter.

### Snapshot facts keys

*Snapshot facts* carries every scalar figure of the analysis as one `key | value` row, sorted ordinally by key. The keys are the API's serialised property names, generated by reflection over `CopilotAdoptionSummary`, so a figure added to the analysis reaches the sheet without anyone listing it.

- **A figure inside a section is keyed by the section and the figure, joined by a dot**, at any depth: `agents.activeAgents`, `seatHolderTimeSavedEstimate.credits.outlookMinutesPerAction`. Before [#640](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/640) nested sections were skipped, so no agent figure could be compared between two exports.
- **A list is written as its row count**, for example `warnings.count` or `agents.usageByAgent.count`. Its rows are on their own sheets.
- **A breakdown with a fixed set of values has a row per value, keyed by the value's stable name**: `bandBreakdown.NeverUsed` to `bandBreakdown.Champion`, `agents.healthBreakdown.Retire` to `agents.healthBreakdown.Keep`, and `coworkValueEstimate.activities.sendEmail`. A key is never a display label, and never tenant data such as a department or agent name.
- **The keys come from the product, not the data.** A section that wasn't measured still writes all of its keys, blank, so two exports line up row for row.
- **A key added in a later build has no value in an earlier export.** That is a change in the product, not in adoption.
- `options`, `diagnostics` and `leadershipComparison` are deliberately excluded. Options are on *Settings*, timings on *Run diagnostics*, and the independently refreshed leadership comparison has its own *Leadership comparison* sheet. The comparison script does not compare that sheet.

| Key family | What it holds |
|---|---|
| *(no prefix)* | The headline figures, Cowork use and readiness, the reclaim tiers, and the period itself (`generatedUtc`, `fromUtc`, `toUtc`, `windowDays`) |
| `agents.` | The agent estate: `activeAgents`, `knownAgents`, `customAgents`, `agentUsers`, `licensedAgentUsers`, `agentInteractions`, `interactionsPerAgentUser`, `historyDays`, `mostPopularAgent`, `mostVersatileAgent`, a row per health verdict, and the row counts of its lists. These are the baselines for the 2026 Work Trend Index's agent measures |
| `bandBreakdown.` | Licensed users in each engagement band |
| `dataSources.` | Which imports supplied data, the dates and period of Microsoft's usage reports, and whether the tenant conceals user information |
| `unlicensed.` | Unlicensed Copilot Chat: `activeUsers`, `interactions`, `interactionsPerUserPerMonth`, `agentUsers`, `truncated` |
| `coworkCreditPosition.` | **Copilot Studio capacity snapshot**, not Cowork usage or credits available to Cowork. The legacy key family remains unchanged: `available`, `entitled`, `consumed`, `available_credits`, `payAsYouGoConsumed`, `status`, `snapshotUtc` |
| `coworkValueEstimate.`, `coworkFullRolloutEstimate.`, `coworkWithoutLicenceEstimate.` | The modelled Cowork estimates: `cohortUsers`, `projectedCoworkTasks`, `hoursPerMonthLow`, `hoursPerMonthHigh`, and the observed work they rest on, a row per kind of work under `activities.` |
| `licenceOpportunityEstimate.`, `licenceChatUsersEstimate.`, `licenceAllCandidatesEstimate.` | The modelled licence estimates and their observed inputs: `addressableMeetings`, `addressableMailThreads`, `addressableDocuments`, `hoursPerMonthLow`, `hoursPerMonthHigh`, `candidatesCapped` |
| `seatHolderTimeSavedEstimate.` | Modelled hours for seat holders, their observed inputs (`observedOutlookActions` and the other `observed*` counts), and under `credits.` the minutes credited per action |
| `userFilter.`, `globalFilter.` | The people filters applied: `matchedPeople`, `directoryPeople`, and the row counts of their conditions |

A change in an observed input is real even when the hours built on it are modelled, and the modelled hours are only comparable when the *Settings* sheets match.

---

## 6. Feature review checklist

Run through this for **every** change to the Copilot Adoption area.

**Purpose**
- [ ] Does this change help answer "who is wasting a licence" or "who needs a licence"? If not, does it belong in Reports → Copilot instead?
- [ ] Does it change a decision, or is it interesting-but-inert?

**Explainability**
- [ ] Does every new figure carry an "i" tip with *what*, *how*, the *formula*, and the *source*?
- [ ] Does the tip quote the **actual options returned by the API** rather than hard-coded numbers?
- [ ] Is any new threshold, weight or normalisation added to `CopilotAdoptionOptions` — with a `[JsonProperty]` camelCase name — and to the methodology tab and this page?
- [ ] Is any explanation that is identical across rows stated **once** rather than per row?

**Honesty**
- [ ] Are percentages shown with their absolute counts?
- [ ] Does the figure degrade to an explicit warning (not a silent zero) when its import is missing?
- [ ] Is a metric hidden entirely rather than shown as "0%" when the feature is not in use on the tenant?
- [ ] Does a normalised figure keep the same meaning across all period options (7 / 28 / 90 / 180 days, and an explicit date range)?
- [ ] Does a new seat-dependent figure use the period's one seat population (today's holders for a rolling window, licence history for a past range), rather than querying licence assignments itself? (§3.7.)
- [ ] Is a modelled figure in hours only, shown as a range with its assumptions, and never added to another estimate? (Principle 2.11.)

**Consistency**
- [ ] Is the scoring logic in `CopilotAdoptionScoring` (one implementation, unit-tested), not duplicated in SQL or TypeScript?
- [ ] Do the CSV export, the on-screen list and the summary all come from the same cached analysis?
- [ ] Do band and action colours match the shared palettes, so two views never appear to disagree?
- [ ] Does an aggregate average the **same population** its other dimensions describe? (The frequency/intensity bubble colours by the *active* users' mean, because both its axes are active-only; the department table uses the whole-population mean, because it is reporting on all the licences.)
- [ ] Does a chart's centre total, or a "these counts sum to…" claim, actually equal the sum of what is drawn? Aggregates built from the scored rows are capped by `MaxLicensedUsersScored` and are not necessarily the licence count.

**Charts**
- [ ] Does a bubble/area encoding scale by **area**, with no constant added to the radius? Adding a fixed minimum radius silently inflates the smallest categories.
- [ ] Is there axis headroom so the largest marker and its label are not clipped by the SVG viewBox?
- [ ] Does a treemap lay its rows along the **shorter** side of the remaining space? Using the longer side still fills the area exactly but produces unreadable slivers.
- [ ] Is the chart type chosen for the question, not for novelty? Doughnuts and stacked areas are for composition; bars and lines are for comparison; a radar is for *shape*. A radar with many axes, or with axes on different units, looks impressive and says nothing.
- [ ] Does the chart survive greyscale and colour-blindness — is every meaning carried by something other than hue as well? (Principle 2.8.)
- [ ] If a visual is added to the page, is it also added to the Excel export — and vice versa? The two are meant to carry the same report.

**Navigation and empty states**
- [ ] Does every aggregate that names a population drill through to exactly that population, filtered on the **same key it was grouped by**? (Principle 2.9.)
- [ ] Is the resulting filter visible and reversible, rather than a hidden state the reader cannot see or clear?
- [ ] Does this screen have a designed empty state that says *why* it is empty and what to do next? (Principle 2.10.)
- [ ] Are two different measures ever given the same name? "Habit rate" (weighted score) and "how often people open Copilot" (raw days) were one word apart from being indistinguishable.
- [ ] Does each action/label name the **step to take** rather than the state the reader is in, and is it distinct from every other label? Pinned by `EveryActionLabel_IsDistinctAndNamesTheStepToTake`.

**Excel export**
- [ ] Does any new figure appear on the correct sheet, with its explanation?
- [ ] Do the workbook tests still pass? They generate a real file and validate the package, and they are the only thing standing between a malformed part and a customer seeing "Excel found unreadable content".
- [ ] Are new thresholds added to the **Report** sheet? A snapshot that does not record the rules it was scored by cannot honestly be compared with another one.

**Scale** — assume a tenant of ~200,000 users
- [ ] Any new query batched rather than per-user, and SARGable (no `LOWER()` on an indexed column)?
- [ ] Any new aggregation done in the existing in-memory pass rather than as another database round trip?
- [ ] If a new index is proposed, is there a measured before/after benchmark? (See the engineering notes on proving schema changes.)

**Documentation**
- [ ] Is this page updated in the same pull request?
- [ ] Do new user-visible behaviours get a plain-English release-note line?

---

## 7. Known gaps and possible next steps

**Release scope, not issue-title scope.** The behavioural **Transformation Paradox** view (#649) is **deferred**, not shipped: it awaits a decision after the agent-origin and manager-use work, and a prototype only if it adds a distinct insight. The optional [prompt taxonomy](Prompt%20Categories) does not implement #652's O*NET-specific mapping or establish model accuracy. The upcoming settings editor changes only the three score weights and three band thresholds; it does not implement every setting proposed in #683/#684.

Assessed against Microsoft's own 2026 tooling (the M365 admin-centre Copilot dashboard, the Copilot Control System measurement pillar, Viva Insights' Business Impact Report, and Microsoft's free [Analytics Hub](https://microsoft.github.io/Analytics-Hub/) template library) and the commercial tools in this space.

**The strategic shift to be aware of:** "who is using Copilot" is now largely a solved, free, native capability. The frontier has moved to three things — **credit/consumption cost management, defensible business value, and readiness grounded in real data exposure**. Microsoft ships free Power BI templates for all three (ValueLens, Consumption Central, Cowork Credit Chargeback), and competitors compete on idle-licence reclamation *in currency*, oversharing readiness, and cross-vendor "shadow AI" spend.

**The good news:** most of the raw signal is already imported and simply not surfaced.

**Status of the older ideas below.** This is an ideas archive, not a promise that every item ships in this release. Model/plugin mix and labelled-resource share are now surfaced on the upcoming [DLP governance section](Copilot#copilot-governance-signals). Actual attributed credits have their own [Agent costs](Agent%20Costs) view; automatic reconciliation with audit estimates is not established. Currency-based ideas would change the tool's current **hours-only** contract and need a separate product decision.

### Tier 1 — high value, data already captured

| # | Feature | Why it matters | Data |
|---|---|---|---|
| 1 | **Copilot Credits cost analytics and chargeback** | Cowork and agents put Copilot on a metered bill. "What are we spending, on whom" is the budget owner's first question. Roll up to licence/department/manager, add a showback view and a forecast against a prepaid pack | `copilot_chats.copilot_credit_estimate_total` **and** the `_json` breakdown are already stored per interaction |
| 2 | **Cost per *active* user** | Licence price plus credits divided by active or habitual users — what each productive user actually costs once idle licences are amortised | Above + a per-licence cost input |
| 3 | **Reclaimable spend in currency** | Turns the reclaim count into the number a CFO acts on. Four buckets: purchased-but-unassigned, assigned-never-used, dormant, active | Needs Graph `subscribedSkus` for purchased-vs-assigned |
| 4 | **Model mix / deep-reasoning share** | Premium models carry far more credit weight. Flags expensive usage patterns | `copilot_ai_models` already detects deep-reasoning models |
| 5 | **Grounding rate** | Share of interactions grounded in tenant content vs generic chat. Low grounding means a licence is buying what free Copilot Chat already gives — a *downgrade* recommendation the tool cannot currently make | `copilot_event_files`, `copilot_event_accessed_resources` |
| 9 | **Data-exposure signal** | Which interactions actually touched unlabelled or highly-sensitive content. Defensible precisely because it is what Copilot *did* touch, not a hypothetical scan | `CopilotEventAccessedResource.SensitivityLabelId` is already stored |

### Tier 2 — valuable, heavier or needs a new import

- **Actual credit consumption:** available separately through [Agent costs](Agent%20Costs), with delegated consumption in the upcoming release. A billed agent's identifier is not automatically matched to its audit identifier, so this is not an implemented estimate-versus-bill reconciliation.
- **Deterministic hours models:** the current seat-holder/licence/Cowork models expose inputs and **per-reader assumptions**, not extra tenant settings in the six-control editor. Crediting meetings by reliably imported actual duration remains a separate idea; the current fixed credit is visibly modelled.
- **Before/after adopters vs matched non-adopters** — a difference-in-differences view of workload behaviour, like Viva's Business Impact Report but from data we already hold. Needs licence-assignment dates, which the user import records from the next stable release after build 1846 ([Database schema → Licence history](Database%20Schema#licence-history)), so it can only cover people licensed after that.
- **Time-to-first-value and time-to-habit by onboarding cohort.**
- **Agent depth:** the upcoming usage-based breadth, depth, builders, reach and growth measures are described in §3.9 and the Agents section. Do not interpret them as billed credits or a proven billed/audit identity join.
- **Shadow / third-party AI usage** — the "paying twice for AI" signal. Our importer currently handles `CopilotInteraction` only; `ConnectedAIAppInteraction` / `AIAppInteraction` are separate ingestible operations.
- **Survey comparison guidance** — compare approved, aggregated employee-survey results with the adoption workbook outside the product; see [Pairing usage with an employee survey](Copilot%20Adoption%20User%20Guide#pairing-usage-with-an-employee-survey). Survey ingestion and individual-response linkage are not part of this feature.

### Deliberately rejected

- **AI-generated narrative summaries.** Microsoft is adding a natural-language analyst agent. This breaches design principle 2.1 outright: prose that reads authoritatively and cannot be verified. Our template-based per-user justifications are deterministic and traceable, which is the *better* answer, not a lesser one.
- **A named-user fluency leaderboard.** Microsoft's Readiness Report ranks individuals to find "natural champions". Ranking named individuals against each other is a stated non-goal (§1). A department- or cohort-level wave-planning version is fine; a per-person ranking is not.
- **Generic usage reporting.** Prompts, trends and per-app breakdowns for their own sake belong in Reports → Copilot. Anything here must be framed around licence spend, cost drivers or value.

### Still open from earlier reviews

- **Pre-aggregated rollups.** *Re-scoped after measurement — see "Measured at scale" below.* The analysis derives everything from repeated joins over the raw Copilot facts. Rollups maintained at import time remain the answer for the widest windows and are the prerequisite for the credit analytics above being affordable, but they are **no longer the first fix**: the dominant cost turned out to be how the aggregate was written, not how much data it read, and that has been fixed without any schema change. This is still the largest piece of engineering on this list and needs migrations plus the before/after benchmarks the schema-change policy requires.
- **Streaming the workbook** rather than buffering it, and a per-worker concurrency limit on export.
- **Caching only compact summary data** and paging detail from a persisted analysis, rather than holding the whole scored object graph per window.

### Measured at scale

Historical engineering benchmark on a synthetic **200,000-user tenant** — 60,000 Copilot licences, 34,000 with activity, **12,000,000 interactions over 365 days** — against `LicensedUsersSql`, with `SET STATISTICS IO/TIME`, medians of three runs discarding the cold run. Never against a customer database. The **365-day row is an engineering test, not a selectable portal period**: the portal supports rolling 7/28/90/180 days and past ranges of 7–180 days.

The finding was not what the earlier audit assumed. The fact scan was cheap; **the cost was asking for three `COUNT(DISTINCT ...)` in one `GROUP BY`**. SQL Server streams a *single* distinct aggregate cheaply, but two or more force it to fan the input out through a spool and process each distinct separately — and that spool was most of the query. It also pushed the query past the 90-second command timeout, so on a large tenant the report **degraded to a warning rather than merely being slow**.

| Window | | Logical reads | of which worktable | Elapsed |
|---|---|---|---|---|
| 28 days (default) | before | 114,750,742 | 25,413,875 | 281 s |
| | **after** | **772,272** | 232 | **73 s** |
| 365 days (widest) | before | 115,172,403 | 25,835,536 | 303 s |
| | **after** | **818,851** | 792 | **135 s** |

Both metrics improve at both selectivities and the spool disappears. Isolation runs confirmed the cause precisely: removing *one* of the three distinct counts changed almost nothing (36.6M reads), removing all three collapsed the query to 92k — and narrowing `app_host` from `nvarchar(MAX)`, the intuitive suspect, was worth about 1%.

Correctness was gated before performance: old and new aggregates were run side by side over the same window and compared row for row — **33,999 rows each, zero differing**. That comparison exists because the real risk is NULL handling: `COUNT(DISTINCT CASE WHEN ... END)` ignores NULLs implicitly, whereas the rewrite must exclude them explicitly.

`LicensedUsersQuery_NeverAsksForSeveralDistinctCountsInOneGrouping` pins the shape, because re-introducing it is an innocent-looking edit whose damage only appears on a tenant nobody tests against.

These query timings are not full API acceptance results or a guarantee for a particular SQL tier. In particular, the 135-second engineering result exceeds the usual 90-second per-query budget; it must not be described as a successful selectable 365-day report. Wider-history rollups and other query-shape work remain separate engineering decisions.

---

## 8. Demo and test data

The tool can only be demonstrated — or reviewed — on a population that actually varies. Scattering *N* interactions randomly across *N* users, which is what volume/importer testing wants, gives every licensed user near-identical usage: the whole tenant lands in one band, and the funnel, the treemap, the profile radar and every "who should I target" panel correctly show nothing. That looks like a broken tool.

`Tests.FakeDataGen` therefore has an **adoption scenario** mode, offered (default yes) by *Generate combined profiling data (O365 + Copilot)*:

```
Shape Copilot usage into adoption personas (all funnel stages, contrasting departments)? [Y/n]
```

It plants:

- **Every funnel stage** — Champion, Established, Developing, Trialling, Dormant and Never used.
- **Several different *shapes* at similar scores** — "frequent but shallow" (63), "deep but narrow" (58) and "broad but occasional" (49) all sit close together, so the profile radar and the per-component breakdown have something real to distinguish. A tool reporting one number would call these the same user; they need opposite interventions.
- **Contrasting departments** — each department is assigned a Leading / Progressing / Lagging maturity, so the department charts show variation rather than a flat line.
- **Reclaimable licences** — including licences still assigned to disabled accounts.
- **An unlicensed population with real Copilot usage**, which is what the licence-opportunity ranking is built from.
- **One agent per health verdict** — Keep, Review, Retire and New. These need first/last-use dates up to ~115 days back, so the scenario deliberately reaches past the requested spread; a 90-day run could otherwise never produce a retirement candidate.

Persona targets are expressed only in the three signals the analysis actually measures — distinct active dates, interactions per active date, and distinct `app_host` values — so the bands are produced by the real scoring code rather than asserted by the generator. At startup the generator **re-scores every persona through `CopilotAdoptionScoring` and warns if any no longer lands in the band it claims**, which is what stops a change to a tuning default from silently turning the demo tenant into something that no longer demonstrates what this page describes.

> Volume and performance testing should answer **no** to the persona prompt, or use *Generate fake Copilot activity*, which keeps the original random scatter.

---

## 9. Monitoring and telemetry

The analysis is the most expensive thing the web application does, and its failure mode is quiet: a query that exceeds the 90-second command timeout **degrades to a warning on the page rather than an error**, so a tenant can sit with a half-populated report for months and never raise a ticket. Telemetry exists to make that visible to an operator instead of only to whoever happens to open the page.

It is sent to the solution's own Application Insights resource (the web app's `AppInsightsConnectionString` setting). The web app sends **custom events, traces and exceptions only** — it does not install the Application Insights HTTP modules, so there is no `requests` or `dependencies` telemetry to look for. There are two custom events:

| Event | When | Use it for |
|---|---|---|
| **`CopilotAdoptionLifecycle`** | Many per run, as each boundary is crossed, plus a heartbeat every 30 seconds | Diagnosing a run that is slow, stuck, failing or was killed. **This is the one to start with**: it exists while the run is still going and survives a run that never finishes |
| **`CopilotAdoptionAnalysis`** | One per **completed** run | Trends, percentiles and alerts across runs. It is *not* emitted by a run that hangs, crashes or is recycled |

The lifecycle events carry the run's `RunId` as a dimension. Every event of the run, and any exception it raised, also has it as `operation_Id` — and that is the **only** place the completion event carries it, so join `CopilotAdoptionAnalysis` on `operation_Id`. From the next release the id is also returned to the browser — `runId` in the 202 "still building" body, an `X-CopilotAdoption-RunId` header, and `diagnostics.runId` in the summary JSON — so a customer's browser trace (HAR) identifies the exact run. Nothing in either event is derived from tenant data: every value is a duration, a count, a compile-time name, a type name or a numeric error code.

### The lifecycle stream

| `Stage` | Meaning |
|---|---|
| `Started` | A run began for `WindowDays` (and a licence override if `HasSeatOverride`) |
| `Queued` / `GateAcquired` / `GateBypassed` *(next release)* | Each web app instance runs at most two analyses at once, plus one more on the overflow slot after a 3-minute wait. The limit is held in the web app's own memory, so a scaled-out plan has that allowance per instance, and while the app restarts with overlapping recycling, the outgoing and incoming copies can briefly each run their own. `Queued` means this run waited for a slot; `GateAcquired.DurationMs` is how long. Heartbeats continue while it waits, with nothing in `ActiveOperations`. `GateBypassed` means this run did not get a slot within 3 minutes and went ahead on the single overflow slot. On its own that does not prove anything is hung — earlier queued runs may simply have taken each slot as it freed — so check whether the runs holding the slots are still heartbeating |
| `GateTimedOut` *(next release)* | Terminal. As `GateBypassed`, but the overflow slot was taken too, so the run was dropped without touching the database rather than adding load. The page keeps polling, and its next poll queues a fresh run with a new `RunId` |
| `QueueFull` *(next release)* | Terminal. Both slots were busy and eight runs were already queued, so the run was turned away at once, without queueing. The page's next poll tries again. Seen repeatedly, more distinct periods and licence overrides are being requested at once than the web app will queue |
| `Abandoned` *(next release)* | Terminal. The run queued, and nobody had asked for its result for 60 seconds with no request still waiting on it, so it never touched the database. It can happen while the run is still queued (it re-checks every 15 seconds) or just after it reaches a slot or the overflow slot. Normal when someone clicks through several periods |
| `StepStarted` / `StepCompleted` / `StepFailed` | One analysis step (licensed users, weekly trend, opportunities, Cowork readiness...) |
| `QueryStarted` / `QueryCompleted` / `QueryFailed` | One SQL query inside a step, named in `Query` |
| `ScoringStarted` / `ScoringCompleted` | The in-memory scoring of the loaded rows |
| `ServiceReturned` → `CachePublished` → `CompletionTelemetryReturned` | The analysis finished and callers can already read it (the cache is written before either of the first two is sent) → publication confirmed → the completion event was handed to the channel |
| `Failed` | Terminal. The run threw; an exception with the same `RunId` is in the `exceptions` table |
| `Heartbeat` | Every 30 s while the run is alive, with `ActiveOperations` (what is running right now), working set, managed heap, Gen2 collections, free thread-pool workers and timer drift |
| `HostStopping` | The web app shut down during the run; `ShutdownReason` says why |

**Reading a failed query.** On builds up to and including 1838, `QueryFailed` carries only `ExceptionType`, the *innermost* exception's type. A SQL command timeout's innermost exception is `Win32Exception` (SqlClient wraps "The wait operation timed out" in a `SqlException` with error number -2). So on those builds, read **`ExceptionType = Win32Exception` with `DurationMs` ≈ 90,000 as a command timeout**. `SqlException` covers every other SQL error, and the page's warning text says which. From the next release, failure events also carry:

- **`FailureKind`**, one of:
  - `Timeout`
  - `Deadlock`
  - `Throttled`
  - `Unavailable`
  - `Connection`
  - `Permission`
  - `SchemaMismatch` (the database was not upgraded)
  - `SqlError`
  - `Cancelled`
  - `OutOfMemory`
  - `Other`
- **`SqlErrorNumber`**, for example `-2` for a timeout, `1205` for a deadlock, `208` for an invalid object, or `10928`/`40501` for Azure SQL resource limits.
- **`Win32ErrorCode`**.
- **`ExceptionChain`**: the exception type names, outermost to innermost.

**What the last event of a stuck run tells you:**

| Last evidence | What it proves |
|---|---|
| No `Started` event and an immediate page | A 10-minute web-process cache hit; nothing ran |
| `QueryStarted` without `QueryCompleted` | That query had not returned: connection, SQL execution, transfer and materialisation are all inside this boundary. Query Store says whether SQL itself finished |
| `QueryCompleted` without `StepCompleted` | SQL returned; the C# projection for that step did not finish |
| All steps complete, no `ScoringCompleted` | Final in-memory scoring stalled or failed |
| Repeating `Heartbeat` | The run is alive; read `ActiveOperations` to see what it is waiting on |
| `HostStopping` | A graceful shutdown interrupted the run |
| No terminal event, and the next run has a new `InstanceId` | Abrupt process loss (recycle, out-of-memory, crash) |

### The completion event

Every completed analysis also emits one **`CopilotAdoptionAnalysis`** event, with per-step durations as *measurements* (numbers), not dimensions (strings) — so they can be percentiled and charted without casting.

| Where | What |
|---|---|
| `customDimensions` | `WindowDays`, `WarningCount`, `Outcome` (`Complete` / `Degraded`), `TimedOut`, `SlowestStep`; from the next release also `FiguresIncomplete` and `FailedSteps` |
| `customMeasurements` | `TotalMs`, plus `<Step>Ms` for every completed step, including `SeatHolderTimeSavedMs` (§3.6). Failure counters include `FailedQueryCount`, `TimedOutQueryCount` and `IncompleteReasonCount`; the upcoming tenant-prompt step adds `MicrosoftReportFiguresMs`. Use the emitted step names rather than assuming a fixed list of measurements. |

> ⚠️ **Do not alert on `Outcome == "Degraded"` on builds up to and including 1838.** There it means `WarningCount > 0`, and almost every real tenant has at least one caveat that is not a failure — the Cowork eligibility note is added on every run that sees any Cowork use. From the next release `Outcome` is `Degraded` only when the figures are known to be incomplete (`FiguresIncomplete`: a query failed, or data is still being backfilled) or a query or step failed. `TimedOut` changes the same way: from meaning "some step took 90 s or more" to meaning "a query was classified as a timeout". On older builds, use the `QueryFailed` query below instead.

Step names come from `CopilotAdoptionSteps` and query names from `CopilotAdoptionQueries`, so a saved query or alert keeps working across releases.

### Queries an operator actually wants

**One row per run — start here, and find your `RunId`:**

```kusto
customEvents
| where timestamp > ago(1d) and name == "CopilotAdoptionLifecycle"
| extend RunId = tostring(customDimensions.RunId), Stage = tostring(customDimensions.Stage),
         WindowDays = toint(customDimensions.WindowDays), ElapsedMs = tolong(customMeasurements.ElapsedMs)
| summarize Started = min(timestamp), LastEvent = max(timestamp), MaxElapsedMs = max(ElapsedMs),
            Stages = make_set(Stage, 64), FailedQueries = countif(Stage == "QueryFailed"),
            FailedSteps = countif(Stage == "StepFailed"), Heartbeats = countif(Stage == "Heartbeat")
            by RunId, WindowDays, InstanceId = tostring(customDimensions.InstanceId)
| join kind=leftouter (
    customEvents
    | where timestamp > ago(1d) and name == "CopilotAdoptionAnalysis"
    | project RunId = operation_Id, FiguresIncomplete = tostring(customDimensions.FiguresIncomplete)
  ) on RunId
| extend Published = set_has_element(Stages, "ServiceReturned") or set_has_element(Stages, "CachePublished")
| extend Outcome = case(
    set_has_element(Stages, "Failed"), "Failed (exception)",
    set_has_element(Stages, "GateTimedOut"), "Dropped: no slot within the queue wait",
    set_has_element(Stages, "QueueFull"), "Turned away: queue full",
    set_has_element(Stages, "Abandoned"), "Abandoned before it touched the database",
    Published and (FailedQueries > 0 or FailedSteps > 0), "Completed - DEGRADED",
    Published and FiguresIncomplete == "true", "Completed - figures incomplete",
    set_has_element(Stages, "CompletionTelemetryReturned"), "Completed",
    Published, "Completed (completion event not confirmed)",
    set_has_element(Stages, "HostStopping"), "Interrupted (host stopping)",
    LastEvent < ago(2m), "Stopped with no terminal event (process lost?)",
    MaxElapsedMs > 600000, "Still running after 10+ min (the page has given up)",
    "Running")
| project Started, RunId, WindowDays, Outcome, TotalSec = round(MaxElapsedMs / 1000.0, 1),
          FailedQueries, FailedSteps, Heartbeats, InstanceId, LastEvent
| order by Started desc
```

"Completed" means the run finished without a failed query or step, which is not the same as complete figures: they can also be incomplete while the Copilot interaction backfill is catching up. From the next release the query picks that up from the completion event's `FiguresIncomplete`; on 1838, which does not send it, check the page's banner or `figuresIncomplete` in the summary JSON.

`CachePublished` is the moment the page could show the result. The cache is written just before `ServiceReturned` is sent, so either of the two means the result was available; the query treats them alike. `CompletionTelemetryReturned` only confirms the completion event was handed to the channel afterwards. A run with the first and not the second, long after it finished, produced its result, but its `CopilotAdoptionAnalysis` event is unconfirmed — look for one with the same `operation_Id`, since the event can arrive when its confirmation does not. A `StepFailed` with no `QueryFailed` is still a degraded run: the step's own C# code (a projection, or the scoring) failed after its queries had returned.

**Everything one run did, in order:**

```kusto
customEvents
| where timestamp > ago(3d) and name == "CopilotAdoptionLifecycle"
| where tostring(customDimensions.RunId) == "<RunId>"
| project timestamp, Seq = tolong(customMeasurements.Sequence), Stage = tostring(customDimensions.Stage),
          Step = tostring(customDimensions.Step), Query = tostring(customDimensions.Query),
          ExceptionType = tostring(customDimensions.ExceptionType), FailureKind = tostring(customDimensions.FailureKind),
          SqlErrorNumber = tostring(customDimensions.SqlErrorNumber), DurationMs = tolong(customMeasurements.DurationMs),
          ElapsedMs = tolong(customMeasurements.ElapsedMs), Active = tostring(customDimensions.ActiveOperations),
          WorkingSetMB = round(todouble(customMeasurements.ProcessWorkingSetBytes) / 1048576, 0),
          Shutdown = tostring(customDimensions.ShutdownReason)
| order by Seq asc
```

**Which queries fail or are close to the timeout?** Seven days, for trends and for picking the slow ones:

```kusto
customEvents
| where timestamp > ago(7d) and name == "CopilotAdoptionLifecycle"
| extend Stage = tostring(customDimensions.Stage)
| where Stage in ("QueryCompleted", "QueryFailed")
| extend Query = tostring(customDimensions.Query), WindowDays = toint(customDimensions.WindowDays),
         ExceptionType = tostring(customDimensions.ExceptionType), FailureKind = tostring(customDimensions.FailureKind),
         DurationMs = tolong(customMeasurements.DurationMs)
| extend Failure = case(Stage == "QueryCompleted", "",
    isnotempty(FailureKind), FailureKind,
    ExceptionType == "Win32Exception" and DurationMs >= 85000, "Timeout (inferred)",
    ExceptionType)
| summarize Runs = count(), Failures = countif(Stage == "QueryFailed"),
            p50 = percentile(DurationMs, 50), p95 = percentile(DurationMs, 95), MaxMs = max(DurationMs),
            FailureKinds = make_set_if(Failure, Stage == "QueryFailed", 8)
            by Query, WindowDays
| order by Failures desc, p95 desc
```

**Why was SQL slow?** The telemetry says *which* query took the time and how it failed, not what the database was waiting on. For that, take the failing query's UTC window to the Azure SQL database itself: Query Store (Query Performance Insight in the portal) for the top queries by duration and CPU in that window, their wait categories (`sys.query_store_wait_stats`), and the database's CPU, Data IO, Log IO and DTU metrics. A query that is slow only while the importer is running points at contention rather than at the query.

**How slow is the analysis, and which step owns it?**

```kusto
customEvents
| where name == "CopilotAdoptionAnalysis"
| summarize p50 = percentile(todouble(customMeasurements.TotalMs), 50),
            p95 = percentile(todouble(customMeasurements.TotalMs), 95),
            runs = count()
        by window = tostring(customDimensions.WindowDays)
```

```kusto
customEvents
| where timestamp > ago(7d) and name == "CopilotAdoptionAnalysis"
| mv-expand kind=array m = customMeasurements
| extend Step = tostring(m[0]), Ms = todouble(m[1])
| where Step endswith "Ms" and Step != "TotalMs"
| summarize p50 = percentile(Ms, 50), p95 = percentile(Ms, 95), MaxMs = max(Ms) by Step
| order by p95 desc
```

**Were several periods analysed at once?** Overlapping runs compete for the same database.

```kusto
customEvents
| where timestamp > ago(1d) and name == "CopilotAdoptionLifecycle"
| summarize Start = min(timestamp), End = max(timestamp), WindowDays = take_any(toint(customDimensions.WindowDays))
            by RunId = tostring(customDimensions.RunId)
| mv-expand Minute = range(bin(Start, 1m), bin(End, 1m), 1m) to typeof(datetime)
| summarize ConcurrentRuns = dcount(RunId), Windows = make_set(WindowDays) by Minute
| where ConcurrentRuns > 1
| order by Minute desc
```

**Web-process memory during analyses** (each cached analysis holds tens of thousands of rows per list):

```kusto
customEvents
| where timestamp > ago(7d) and name == "CopilotAdoptionLifecycle"
| where isnotnull(customMeasurements.ProcessWorkingSetBytes)
| summarize WorkingSetMB = max(todouble(customMeasurements.ProcessWorkingSetBytes)) / 1048576
            by bin(timestamp, 10m), cloud_RoleInstance
| render timechart
```

Suggested alerts. The [Health Alerts](Health%20Alerts) procedure alerts on the **number of rows** a query returns, so each query below returns rows only when there is something to act on:

- **any `QueryFailed` in 24 hours**:

  ```kusto
  customEvents
  | where timestamp > ago(24h) and name == "CopilotAdoptionLifecycle"
  | where tostring(customDimensions.Stage) == "QueryFailed"
  | summarize Failures = count(), Queries = make_set(tostring(customDimensions.Query), 16)
  | where Failures > 0
  ```

  The last line matters: a `summarize` with no `by` returns a row even when nothing matched, which would fire the alert every time;
- **a run with no terminal event after 15 minutes** — stuck, very slow, or lost with its process:

  ```kusto
  customEvents
  | where timestamp > ago(1h) and name == "CopilotAdoptionLifecycle"
  | summarize Started = min(timestamp), Stages = make_set(tostring(customDimensions.Stage), 64)
              by RunId = tostring(customDimensions.RunId)
  | where Started < ago(15m)
  | where array_length(set_intersect(Stages, dynamic(["ServiceReturned", "CachePublished", "Failed", "HostStopping",
                                                      "Abandoned", "GateTimedOut", "QueueFull"]))) == 0
  ```

- a warning-level rule on **`p95(TotalMs)` above 60 seconds** for any window:

  ```kusto
  customEvents
  | where timestamp > ago(24h) and name == "CopilotAdoptionAnalysis"
  | summarize p95Ms = percentile(todouble(customMeasurements.TotalMs), 95), Runs = count()
              by WindowDays = tostring(customDimensions.WindowDays)
  | where p95Ms > 60000
  ```

They sit alongside the rules on the [Health Alerts](Health%20Alerts) page. Note that page's caveat: `ImporterHeartbeat`, and the `HealthCheck` probes most of its rules look for, come from a later runtime phase (today only the blob checkpoint reports a `HealthCheck`), so until then its liveness rule relies on `FinishedImportCycle`.

> **Asking a customer for evidence?** The lifecycle events are privacy-safe by design and can be shared as they are. Exception *messages* (`innermostMessage`, and the `message` of traces) can quote data values. Ask for exception *types* only, or have the customer review them before sending.

### Exceptions

Workbook generation failures are tracked as App Insights *exceptions* (`TrackException`) plus an error trace, because a failure there is a defect in this application rather than anything the caller did. The endpoint deliberately returns a plain message instead of the exception text — the default Web API behaviour would put the stack trace in a response body reachable by every admin user.

Telemetry never changes request behaviour: every tracking call in this feature is wrapped so that a logging failure cannot turn a working request into a broken one, or replace a useful error with a confusing one.

---

## Related pages

**The Copilot section**

- [Copilot analytics](Copilot) — what Copilot data is collected and when
- [Copilot Adoption – User Guide](Copilot%20Adoption%20User%20Guide) — the practical how-to for this tool
- [Agent costs](Agent%20Costs) — Copilot Studio credits and Azure spend per agent

**Elsewhere**

- [Activity & Usage Analytics](Analytics)
- [Analytics data model](Analytics%20-%20Data%20model)
- [Configuration reference](Configuration%20Reference)
