## Guide topics

This entrypoint links to focused guides; detailed procedures, limitations and reference material are retained in the pages below.

- [Copilot Adoption Scoring Reference](Copilot%20Adoption%20Scoring%20Reference)
- [Copilot Adoption Time Saved Reference](Copilot%20Adoption%20Time%20Saved%20Reference)
- [Copilot Adoption Period Reference](Copilot%20Adoption%20Period%20Reference)
- [Copilot Adoption Manager Reference](Copilot%20Adoption%20Manager%20Reference)
- [Copilot Adoption Agent Measures](Copilot%20Adoption%20Agent%20Measures)
- [Copilot Adoption Source Reference](Copilot%20Adoption%20Source%20Reference)
- [Copilot Adoption Screen Reference](Copilot%20Adoption%20Screen%20Reference)
- [Copilot Adoption Workbook Reference](Copilot%20Adoption%20Workbook%20Reference)
- [Copilot Adoption Capability Comparison](Copilot%20Adoption%20Capability%20Comparison)
- [Copilot Adoption Snapshot Comparison](Copilot%20Adoption%20Snapshot%20Comparison)
- [Copilot Adoption Review and Limitations](Copilot%20Adoption%20Review%20and%20Limitations)
- [Copilot Adoption Demo Data](Copilot%20Adoption%20Demo%20Data)
- [Copilot Adoption Telemetry](Copilot%20Adoption%20Telemetry)
- [Copilot Adoption Diagnostic Queries](Copilot%20Adoption%20Diagnostic%20Queries)

---

This page is the **specification** for the Copilot Adoption area of the admin site (`/copilot-adoption`). It is not a how-to — it describes what the tool is *for*, what every figure on it means, and the rules any new feature has to satisfy.

> **Release status: shipped in Stable 1854; [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856) is now the Latest.** 1854 includes manager modelling, agent breadth/depth/reach and settled growth, Microsoft's tenant prompt line, recursive Snapshot facts and the [33-field governed settings editor](Copilot%20Adoption%20Settings). Historical-period/time-saved features predate that release. #683 is completed; #684's operational activation-window portion remains open and is not a shipped control.

> **Reporting direction (#261):** this portal replaces the requested Power BI adoption version, which is deprecated. Unrelated PBIT reports remain separate supported reporting solutions.

> **Looking for how to use it?** See the [Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) — walkthroughs, worked scenarios, a glossary, and what each warning means.
>
> **Setting up access?** See [minimum permissions for Copilot Adoption](Copilot%20Adoption%20permissions) for the required runtime grants and optional add-ons.

For a standalone mapping from the research questions to operator actions, denominators, data flows and limitations, see [Work Trend Index](Work%20Trend%20Index). It distinguishes the product's tenant evidence from Microsoft's publisher-wide telemetry and self-reported survey.

> **Use this page whenever the tool is changed.** Every pull request that adds or alters a figure, chart, list or export in this area should be reviewed against the [feature review checklist](Copilot%20Adoption%20Review%20and%20Limitations#6-feature-review-checklist) at the bottom, and this page should be updated in the same change. If a proposed feature does not fit the purpose below, that is a finding worth raising rather than a reason to quietly widen the scope.

### Contents

- [Purpose](#1-purpose) and [design principles](#2-design-principles)
- [Measures and scoring](Copilot%20Adoption%20Scoring%20Reference#3-what-the-tool-measures), including [historical ranges](Copilot%20Adoption%20Period%20Reference#37-the-reporting-period-rolling-windows-and-past-date-ranges)
- [Manager modelling](Copilot%20Adoption%20Manager%20Reference#38-do-managers-use-copilot-themselves-manager-modelling) and [agent breadth, depth, builders and reach](Copilot%20Adoption%20Agent%20Measures#39-agent-breadth-and-depth-builders-and-reach)
- [Data sources](Copilot%20Adoption%20Source%20Reference#4-data-sources-and-their-caveats) and [Microsoft tenant prompt figures](Copilot%20Adoption%20Source%20Reference#41-microsofts-tenant-prompt-figures)
- [Screens](Copilot%20Adoption%20Screen%20Reference#5-the-screens), including [agent growth](Copilot%20Adoption%20Screen%20Reference#agent-growth-year-on-year)
- [Workbook](Copilot%20Adoption%20Workbook%20Reference#5b-excel-export--the-point-in-time-snapshot) and [comparison procedure](Copilot%20Adoption%20Snapshot%20Comparison#5d-taking-a-baseline-and-comparing-two-exports)
- [Reference capability comparison](Copilot%20Adoption%20Capability%20Comparison#5a-capability-coverage-vs-the-ai-in-one-dashboard)
- [Feature review checklist](Copilot%20Adoption%20Review%20and%20Limitations#6-feature-review-checklist), [known gaps](Copilot%20Adoption%20Review%20and%20Limitations#7-known-gaps-and-possible-next-steps), [demo data](Copilot%20Adoption%20Demo%20Data#8-demo-and-test-data) and [monitoring](Copilot%20Adoption%20Telemetry#9-monitoring-and-telemetry)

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
