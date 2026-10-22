[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Capability Comparison**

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

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Workbook Reference](Copilot%20Adoption%20Workbook%20Reference) · [Next: Copilot Adoption Snapshot Comparison](Copilot%20Adoption%20Snapshot%20Comparison)
