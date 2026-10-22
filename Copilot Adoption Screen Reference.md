[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Screen Reference**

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
| **Licensed and unlicensed side by side** | Departments with idle licences *and* heavy unlicensed use — a reallocation, not a purchase. In 1852 it also carries each department's agent breadth, depth and builders, with the tenant-wide figures above the table (§3.9) |
| Adoption by country | The same measures for organisations that run enablement regionally |

**First-run state.** When the analysis completes and finds zero Copilot licences, the Overview is replaced by a designed empty state rather than seventeen cards each saying "no data" — which reads as a broken page rather than an unfinished import. It names the three usual causes in the order they are worth checking (licence import not run yet; a Copilot SKU this build does not recognise; the tenant genuinely holds no licences) and, when unlicensed Copilot activity *was* found, says so, because that combination almost always means the licence import is incomplete.

### Licensed users

Per-user list with server-side search, band / **recommended-action** / department filters, "Cowork users only", "Disabled accounts only", sorting and CSV export. Carries a short action tag per row with the meanings stated once above the table. The action filter is what the enablement-plan drill-through sets, and it is a normal, visible, reversible filter — arriving here from a click never leaves the reader on a filtered list with no way to see how they got there.

Above the list sits *Seat holders' time saved (modelled)*: see §3.6.

### Unlicensed usage

Unlicensed Copilot Chat as a population in its own right — headline users/interactions/habitual count, its own habit strip using identical rules to the licensed one, usage by app, and usage by department. This is the one Copilot population Microsoft's own reporting cannot see at all.

### Agents

The Copilot agent estate: active/known/custom counts, most-used and most-versatile agent, an inventory-health donut, a treemap of interactions per agent, agent usage by department, and the full inventory table with a **Keep / Review / Retire / New** verdict and a stated reason for each agent. Stable 1852 adds **reach**: departments reached and the home department's share of users (§3.9).

#### Agent growth, year on year

**Available in 1852.** One line under the agent headline figures compares use in the most recent closed 28-day window with the window 364 days earlier, with a sparkline of the windows between. This compares the organisation **with itself**, not with a Microsoft growth target.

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

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Source Reference](Copilot%20Adoption%20Source%20Reference) · [Next: Copilot Adoption Workbook Reference](Copilot%20Adoption%20Workbook%20Reference)
