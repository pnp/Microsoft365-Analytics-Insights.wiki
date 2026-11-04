[Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) → **Copilot Adoption Charts Guide**

## The tabs

### Executive view and Analyst view

**Executive view** is the concise summary for a licence/enablement discussion. **Analyst view** contains detailed evidence, information buttons, SQL popovers and the breakdowns below. Captures use the released UI with local synthetic fixtures, not a deployed data pipeline; historic `overview-*` image filenames now illustrate Analyst view.

**1. Where you stand**
- **Headline cards** — licences, adoption, habit, reclaimable licences, engagement, unlicensed use, recommended candidates.
- **Time already saved by seat holders** — a headline card with a modelled range of hours a month. **Review on Licensed users** opens the detail: see [Time already saved by seat holders](Copilot%20Adoption%20People%20Guide#time-already-saved-by-seat-holders).
- **Where you stand** — the adoption and habit rates as gauges against a judgement scale. The *gap between them* is the finding: adoption near 100% with a habit rate near zero means everyone opened it once.
- **Adoption funnel** — licensed → ever used → active → habitual → champion. The narrowing is the point.

![The adoption funnel, from licensed through to champion](media/copilot-adoption-overview-02-adoption-funnel.png)

**2. What to do next**
- **Enablement plan** — how many people need each action. With **See PII**, **click any row** to jump to the list of exactly those people, ready to filter further or export.
- **Adoption by department** — worst first. This is your running order.
- **Where the unmet demand is** — departments you could rebalance licences into rather than buy for.

![The enablement plan: how many people need each intervention](media/copilot-adoption-overview-03-enablement-plan.png)

![Adoption by department, worst first](media/copilot-adoption-overview-04-adoption-by-department.png)

![Where the unmet demand is](media/copilot-adoption-overview-05-where-the-unmet-demand-is.png)

**3. How Copilot is being used**
- **How often people open Copilot** — raw active days a month, no scoring or weighting. Read it against the habit rate above: lots of "Daily" with a low habit rate means people open Copilot constantly and do very little with it.
- **Engagement mix** and **Where Copilot is used** — the population split, and which surfaces carry the traffic.
- **The shape of adoption** — your typical user against your own champions.
- **Frequency vs intensity** — which departments are frequent-but-shallow and which are deep-but-occasional. The letter inside each bubble is its engagement band, so the chart still reads when printed in black and white.
- **Usage concentration** — whether adoption is broad or carried by a handful of people.
- **Who is doing the Copilot work** and **What Copilot is working on**.

![How often people open Copilot, as raw active days per month](media/copilot-adoption-overview-06-how-often-people-open-copilot.png)

![The shape of adoption: typical user against your own champions](media/copilot-adoption-overview-07-the-shape-of-adoption.png)

![Frequency versus intensity, by department](media/copilot-adoption-overview-08-usage-frequency-and-intensity.png)

![Usage concentration across cohorts of active users](media/copilot-adoption-overview-09-how-concentrated-usage-is.png)

![Who is doing the Copilot work](media/copilot-adoption-overview-10-who-is-doing-the-copilot-work.png)

**4. Trend and wider reach**
- **Weekly trends** — active users, and interaction volume including unlicensed.
- **Licensed and unlicensed side by side** — the reallocation view.
- **Adoption by country** — for organisations that run enablement regionally.

> **Unreleased** ([PR #806](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/806)): unlicensed use, licence candidates and agent use by department leave out departments with fewer people than the segment minimum (5 by default), for every reader. In **Licensed and unlicensed side by side**, a side with one to four people is blank, and so are that department's agent columns.

![Weekly active licensed users](media/copilot-adoption-overview-11-weekly-active-licensed-users.png)

![Weekly Copilot volume, including unlicensed use](media/copilot-adoption-overview-12-weekly-copilot-volume.png)

![Licensed and unlicensed use side by side, per department](media/copilot-adoption-overview-13-licensed-and-unlicensed-side-by-side.png)

![Adoption by country](media/copilot-adoption-overview-14-adoption-by-country.png)

> **Nothing on Executive view?** If the page says "No Copilot licences found", the analysis ran fine and simply found no one holding a Copilot licence. The page lists the three usual causes in the order worth checking — most often the licence import has not completed yet on a new installation.

## Reading the charts

| Chart | Read it as | Common misreading |
|---|---|---|
| **Gauges** | The rate against a judgement scale | The bands are deliberately stepped, not a gradient — 41% and 43% are the same verdict |
| **Funnel** | Each stage is a subset of the one above. The % is conversion from the stage *immediately above*, not from the top | A healthy 90% following a terrible 40% is still a good step |
| **Habit tiles** | Of the people who use Copilot, how often | Percentages are of **active** users, not of all licences. Never-used licences are idle seats, assessed by the reclaim tiers instead |
| **Engagement mix** | The whole licensed population in six exclusive bands | — |
| **Treemap** | Area = share of interactions | Counts interactions, not people. One heavy user can dominate a surface |
| **Frequency vs intensity** | Position, with your own medians as the dividing lines | The lines are *your* medians, not industry targets. Bubble **area** is licences |
| **Radar** | The *shape* of engagement, typical user vs your champions | The gap between the outlines is the finding, not their size |
| **Concentration** | How much of all activity each cohort accounts for | Only active users are ranked |
| **Stacked area** | Total volume and its composition | Only the bottom band sits on a flat baseline, so only it reads precisely |

---

[Return to Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) · [All topics in this guide](Copilot%20Adoption%20User%20Guide#guide-topics)

[Next: Copilot Adoption People Guide](Copilot%20Adoption%20People%20Guide)
