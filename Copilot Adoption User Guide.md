# Copilot Adoption – User Guide

How to use the **Copilot Adoption** area of the admin site to decide who should keep a Microsoft 365 Copilot licence, who should get one, and where to spend your enablement effort.

> **Release status:** this guide covers Stable build 1850 and identifies additions planned for the **upcoming .NET Framework release**. That release is not published yet. Screenshots show synthetic data and an earlier layout; use the written labels and release notes for your installed build.

> This is the practical guide. If you want to know *why* the tool is designed the way it is, or you are adding a feature to it, read [Copilot Adoption Tool](Copilot%20Adoption%20Tool) instead — that page is the specification.

> **About the screenshots.** Every screenshot on this page comes from a demo deployment populated with generated data. The user names, agent names and figures are fictional (Contoso, Fabrikam, Tailspin Toys and similar) — they illustrate the layout, not a real tenant.

**Where to find it:** the portal splits into **Insights** and **Administration**. Copilot Adoption is the third item under Insights.

![The portal, with Copilot Adoption in the Insights navigation](media/copilot-adoption-portal-landing.png)

---

## Contents

- [What this tool is for](#what-this-tool-is-for)
- [Before you start](#before-you-start)
- [Your first fifteen minutes](#your-first-fifteen-minutes)
- [Choosing the reporting period](#choosing-the-reporting-period)
- [The tabs](#the-tabs)
- [Three things people actually use it for](#three-things-people-actually-use-it-for)
- [Reading the charts](#reading-the-charts)
- [The Excel report](#the-excel-report)
- [Changing the score weights and adoption levels](#changing-the-score-weights-and-adoption-levels)
- [Glossary](#glossary)
- [Warnings you might see](#warnings-you-might-see)
- [FAQ](#faq)

---

## What this tool is for

Two questions, and deliberately no others:

1. **Who is paying for a Copilot licence they are not using?**
2. **Who would benefit from a licence they do not have?**

Everything on the page serves one of those, or justifies a number that does.

**It is not** a general Copilot usage report. If you want prompt volumes, key phrases, sentiment or agent chatter for their own sake, that lives in **Reports → Copilot**.

**It does not rank named individuals against each other.** Every per-user list exists to judge whether a *licence* is well placed, which is why the default sort is least-engaged first.

---

## Before you start

The tool needs data. Check **Administration → Service health** (needs the Administration permission) if anything looks empty.

| Import | What you lose without it |
|---|---|
| **User metadata** (licences, department, job title, manager, account status) | Everything. Without licence assignments there is no licensed population and no denominator |
| **Copilot audit log** (`Audit.General` → Copilot) | Per-user engagement, unlicensed Copilot Chat use, per-app breakdown, agents, and the weekly trends. This is the important one |
| **Microsoft Copilot usage report** | A fallback for per-user activity if the audit import is unavailable. Covers licensed users only |
| **Microsoft 365 usage reports** (Teams / Outlook / SharePoint / OneDrive) | The ability to find heavy Microsoft 365 users who have never had a Copilot licence |

If an import is missing the page still works — it tells you what it could not calculate rather than showing a silently wrong number.

**Parts of the page show individual people, and need the See PII permission** (the `Portal.SeePII` app role): the **Licensed users** tab, the people lists for licence opportunities and Cowork readiness, their CSV exports, the *Direct manager* breakdown, the page-wide user filter and the per-person sheets of the Excel report. Without it you see the aggregate figures, and the page says where individual details are hidden. See [Portal permissions](Portal%20Permissions).

> **Expect a delay.** Copilot events reach the Activity API roughly **2–3 days** after they happen, and Microsoft's usage reports are published a few days in arrears. "Yesterday" is never complete.

**The first run of each period is slow.** The analysis reads a lot of audit history and is then cached, so the first load after choosing a new period takes noticeably longer than the second.

---

## Your first fifteen minutes

The period selector and the **Excel report** button sit top right; the six tabs and the headline cards are directly below them, followed by the first section, *Where you stand*. (The example below is showing a 90-day window.)

![The Copilot Adoption page: period selector, Excel report button, tab strip, headline cards and the Where you stand gauges](media/copilot-adoption-adoption-top.png)

1. Open **Copilot Adoption**. Leave the period on **Last 28 days** — it matches Microsoft's own reporting month, so your numbers will line up with theirs.
2. Read the **red and amber headline cards**. *Reclaimable licences* is the money. *Habitual users* is whether the programme is working.
3. Look at the two **gauges**. If adoption is high but habit is low, everybody opened Copilot once and stopped — a very common and very expensive pattern.
4. Scroll to the **adoption funnel** and find the biggest single drop. That is where your effort goes.
5. Open the **Enablement plan** card. It tells you how many people need each kind of intervention.
6. Go to **Licensed users**, sort by *Least engaged first*, and export the CSV. That is your reclaim conversation. (Needs **See PII**.)
7. Go to **Licence opportunities**, tick **Recommended only**, and export. That is your purchase or reallocation case. (Needs **See PII**.)

Anywhere a number surprises you, click the small **ⓘ** next to it. It tells you what the number means, how it was calculated, the formula, and which import it came from.

---

## Choosing the reporting period

*From the next stable release after build 1846.* Earlier builds offer only the rolling periods.

The period controls sit at the top of the page. There are two kinds of period, and they behave differently:

| | **Rolling period** | **Past date range** |
|---|---|---|
| **How to choose it** | The **Period** list: *Last 7 days*, *Last 28 days*, *Last 90 days* or *Last 180 days* | **Last calendar month**, **Last calendar quarter**, one of the settled presets (*Last settled week*, *Last 4 fully settled weeks*, *Last 90 settled days*, *Last 180 settled days*), or **Custom range** |
| **Dates covered** | Up to now | Whole UTC calendar days, ending yesterday at the latest |
| **Seat holders** | People who hold a Copilot licence today | People who held one at any point in the range, from the recorded licence history |
| **Named lists and their exports** | Shown, with **See PII** | Hidden for everyone; the counts stay |

- **Last calendar month** and **Last calendar quarter** are the previous full UTC calendar month and quarter: on 4 October, September and July to September.
- **The settled presets** end on the latest Sunday that is at least three days old, the same presets as [Licence activity](Licence%20Activity#reporting-dates-and-coverage). They are past ranges, so *Last 4 fully settled weeks* is not the same as *Last 28 days*.
- **Custom range:** enter **From** and **To**, then select **Apply**. The range must be 7 to 180 days long, counting both ends, and end no later than yesterday (UTC).
- While a past range is active, the **Period** list says **Custom range**. Choose one of its rolling periods to go back.

Each period is analysed and cached on its own, so the first load of a new range is slow, like the first load of a new rolling period.

### What a past range shows

- **Everyone who held a seat during the range.** Someone who held one for only part of the range is expected to be active only for that part: their expected active days are scaled to the days they held a seat, counting overlapping or back-to-back Copilot licences once.
- **One population throughout.** The same seat holders are the licensed population everywhere: in usage by app, licence opportunities, Cowork readiness and time saved by seat holders. Everyone else counts as unlicensed.
- **Today's details.** Department, manager, country, office, company, account status and reclaim exclusions are today's values, not the ones that applied during the range.
- **Reclaim applies only to seats that still exist.** Idle seat holders who no longer hold a seat are left out of the reclaimable figure, and the reconciliation in its **ⓘ** lists them as *"… no longer hold a seat"*.
- **The agent inventory is today's.** It covers the same number of days, ending today.
- **No named lists.** The person lists are hidden, even for readers with See PII: the Licensed users list, **Candidates** on the **Licence opportunities** tab, **People to enable** on the **Cowork** tab, and the manager roll-up. Everything else on those tabs stays: the time-saved section on Licensed users, the licence time-saved estimate on Licence opportunities, and Cowork's time saved, readiness and rollout plan. Where a list would be, a reader with See PII sees a note saying the period hides it; a reader without See PII sees the usual See PII note, and the page's warnings give the period as the reason. The lists' CSV exports are refused, and the Excel report leaves out its per-person sheets. The counts on the Executive and Analyst views stay. Named lists would show people and managers as they are today against activity from the past, so choose a rolling period to act on named people.

The page shows these warnings for a past range:

| Warning | What it means |
|---|---|
| *"This period does not end today, so named reclaim and recommendation lists and their exports are hidden. Counts remain visible; named action lists are only shown for periods ending today."* | Always shown for a past range |
| *"Department, manager, country, office, company, account status and reclaim exclusions are today's values, not historical values for the selected period."* | Always shown for a past range |
| *"The agent inventory remains an as-of-now view even when the reporting period is historical."* | Always shown for a past range |
| *"Licence assignment history is not available yet, so this date range is scored against today's Copilot seat holders. People who held a seat during the range but no longer hold one are missing, and people licensed only after the range may be included."* | No licence history has been recorded yet. The seat holders are today's, which errs both ways |
| *"Licence assignment history starts on {date}. Seat holders before that date are reconstructed from seeded rows held at the first history refresh, so people whose seat was removed earlier are missing, and people first licensed after the selected period may be included from the range start."* | The range starts before the recorded history does. The seat holders are approximate, in both directions |

### Right after upgrading

Licence history starts at the first licence refresh that the user import completes after the upgrade (see [Database schema → Licence history](Database%20Schema#licence-history)):

- **Until that refresh completes**, every past range is scored against today's seat holders, with the *"not available yet"* warning.
- **After it**, a past range that starts before that date gets the *"history starts on"* warning. Everyone who held a seat at the first refresh is treated as having held it from the start of the range, so for the time before the upgrade the seat holders are close to those on the day of the upgrade. Anyone whose seat was removed before the upgrade is missing, and anyone first licensed after the range but before the upgrade is included. Someone licensed part-way through the range is expected to be active from its start, so they look less engaged than they were.
- **A range that starts on or after that date** is based entirely on recorded history, with no warning. Each change is dated by the licence refresh that noticed it, so it is accurate to within one user import.

In practice, a period before the upgrade shows adoption among roughly the seat holders on the day of the upgrade, not the licence changes that happened during it. Periods after the upgrade follow the recorded history.

### Exports and printing

- The Excel report's file name carries the range and then the date it was produced, for example `copilot-adoption-2026-07-01-to-2026-09-30-2026-10-04.xlsx`, and its method sheet states the UTC dates it covers.
- A printed page's header labels the period **Custom range** and gives its dates, for example *Custom range (1 Sep 2026 to 30 Sep 2026)*.
- Scripts can ask for a past range too; see [Copilot Adoption Tool → The reporting period](Copilot%20Adoption%20Tool#37-the-reporting-period-rolling-windows-and-past-date-ranges).

---

## The tabs

### Overview

The executive view, in four numbered sections. They follow the order the questions get asked in.

**1. Where you stand**
- **Headline cards** — licences, adoption, habit, reclaimable licences, engagement, unlicensed use, recommended candidates.
- **Time already saved by seat holders** — a headline card with a modelled range of hours a month. **Review on Licensed users** opens the detail: see [Time already saved by seat holders](#time-already-saved-by-seat-holders).
- **Where you stand** — the adoption and habit rates as gauges against a judgement scale. The *gap between them* is the finding: adoption near 100% with a habit rate near zero means everyone opened it once.
- **Adoption funnel** — licensed → ever used → active → habitual → champion. The narrowing is the point.

![The adoption funnel, from licensed through to champion](media/copilot-adoption-overview-02-adoption-funnel.png)

**2. What to do next**
- **Enablement plan** — how many people need each action. **Click any row** to jump to the list of exactly those people, ready to filter further or export.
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

![Weekly active licensed users](media/copilot-adoption-overview-11-weekly-active-licensed-users.png)

![Weekly Copilot volume, including unlicensed use](media/copilot-adoption-overview-12-weekly-copilot-volume.png)

![Licensed and unlicensed use side by side, per department](media/copilot-adoption-overview-13-licensed-and-unlicensed-side-by-side.png)

![Adoption by country](media/copilot-adoption-overview-14-adoption-by-country.png)

> **Nothing on the Overview?** If the page says "No Copilot licences found", the analysis ran fine and simply found no one holding a Copilot licence. The page lists the three usual causes in the order worth checking — most often the licence import has not completed yet on a new installation.

### Licensed users

Everyone holding a Copilot licence, with their engagement score, band, and a recommended action tag.

Filter by band, **recommended action**, department, Cowork use, or **Disabled accounts only** — a disabled account still holding a Copilot licence is the easiest reclaim there is. Sorting and filtering happen server-side, and **the CSV export is exactly what is on screen**.

Arriving here by clicking a row of the enablement plan pre-sets the action filter. It is a normal filter in the toolbar, so you can widen it, narrow it further, or clear it.

![The Licensed users tab: filters, engagement score, band and recommended action per user](media/copilot-adoption-tab-licensed.png)

#### Time already saved by seat holders

*From the next stable release after build 1846.* The section **Seat holders' time saved (modelled)**, above the list, answers the question a budget owner asks about the seats already bought: *how much time are they giving back?*

It counts the Copilot actions that seat holders took in the period, from the Copilot audit log, restates them as a 28-day month, and multiplies each by a time credit:

| Copilot action | Default credit |
|---|---|
| Outlook | 6 minutes per action |
| Word, PowerPoint and Excel | 6 minutes per action |
| Teams meetings | 30 minutes per **meeting** per person, however many prompts |
| Copilot Chat and other surfaces | 0 minutes: Microsoft has published no per-prompt credit, so these are counted and shown as uncredited actions |

The Outlook and document credits are Microsoft's own Copilot assisted-hours credits. Microsoft credits a meeting summary by the meeting's length, which the import doesn't reliably carry, so meetings get a fixed 30 minutes instead. Agent and Cowork activity is left out altogether; Cowork has its own estimate.

**What you see:**

- **Modelled hours a month**, as a range. The high end applies every credit in full. The low end applies the conservative share, 50% by default. You can change that share in the time-saved models on the **Licence opportunities** and **Cowork** tabs, and this range follows.
- **Excluded users**: seat holders known only from Microsoft's Copilot usage report. That report has prompt counts but no per-action detail, so they can't be modelled.
- The **observed actions a month** of each kind, with the credit applied to each.
- **Departments**: up to ten, those with the most hours at the default credits. A department with fewer than five seat holders isn't shown, and there is no per-person figure.

**Change a credit for your own session.** Type your own minutes into any of the four boxes, and the hours, each department's hours and the headline card follow. Your figures stay in this browser tab: they are never saved, and nobody else sees them. An Excel report you download afterwards uses them too, and its **Seat holders time saved** sheet says the assumptions were entered in the portal.

**When there is no estimate.** The card and this section are left out when the Copilot audit import has no data for the period, and when the estimate's query fails or times out. In that second case the page's *"These figures are incomplete and should not be relied on."* banner lists *seat-holder Copilot time-saved inputs* among what could not be loaded, and the Excel report has no **Seat holders time saved** sheet. If the query ran and the seat holders took no credited actions, the card shows 0 hours: that is a result, not a gap.

**Read it as hours, and on its own.** It is never converted into money, and never added to the licence or Cowork estimates: each answers a different question.

> **Without See PII** you see the headline card, without its **Review on Licensed users** link, but not this section: the Licensed users tab lists people, so it isn't shown to you. The Excel report's **Seat holders time saved** sheet has the same figures.

> **On a large tenant, the first load of a long period is slower.** This estimate adds a query to every analysis. On a synthetic tenant with 60,000 seat holders it took about 8 seconds for 28 days and about 43 seconds for 180 days.

### Unlicensed usage

People using Copilot Chat with no licence, treated as a population in their own right. Microsoft's own reporting cannot see these people at all. Anyone in the **Frequent** or **Daily** tile has built a Copilot habit with no licence, no training and no prompting — the strongest licence case you have.

![Habit formation without a licence, using the same buckets as the licensed population](media/copilot-adoption-unlicensed-01-habit-formation-without-a-licence.png)

Two further cards show where that unlicensed demand is coming from — which surfaces it happens on, and which departments it sits in:

![Where unlicensed Copilot is used](media/copilot-adoption-unlicensed-02-where-unlicensed-copilot-is-used.png)

![Unlicensed use by department](media/copilot-adoption-unlicensed-03-unlicensed-use-by-department.png)

### Agents

Your Copilot agent estate, with a **Keep / Review / Retire / New** verdict and a stated reason for each.

An agent appears only once it has been *used* — the audit log records agents that ran, not agents that exist. **New** agents (first seen recently) are exempt from review on purpose: a brand-new agent with two users has not failed, it has not started.

Three cards frame the estate before you get to the list. **Inventory health** is the size of the clean-up at a glance — every known agent gets exactly one verdict. **Where agent effort goes** shows how concentrated agent use is, which is usually a handful of agents carrying almost everything. **Agent usage by department** attributes that work to the people running it:

![Inventory health: every agent gets exactly one verdict](media/copilot-adoption-agents-00-inventory-health.png)

![Where agent effort goes: interactions per agent](media/copilot-adoption-agents-03-where-agent-effort-goes.png)

![Agent usage by department](media/copilot-adoption-agents-01-agent-usage-by-department.png)

The inventory lists every agent seen in the last 120 days, busiest first, and can be searched by agent name or ID, filtered by verdict, or narrowed to customer-built agents only. The search filters the list you already have, so it responds as you type rather than reloading the page. Long machine-generated agent IDs are shortened with an ellipsis — hover one to read it in full:

![The agent inventory, with a Keep / Review / Retire / New verdict per agent](media/copilot-adoption-agents-02-agent-inventory.png)

The **Type** column says who made each agent: **Customer-built** (your organisation, in Copilot Studio for example), **Microsoft** (one Microsoft ships, such as Cowork), or **Unknown** when the audit log does not say — SharePoint agents, for example. Unknown agents are counted, not guessed: the *Active agents* card shows how many there are, and *Customer-built agents only* leaves them out. See [Agent type](Copilot#agent-type-who-made-it-and-what-kind-it-is) for how each agent is classified.

**Upcoming release: one turn, one interaction.** A Copilot Studio turn in Microsoft 365 Copilot can be audited by both runtimes. Both records are kept, but agent figures count the paired turn once. **Maker testing** in the Copilot Studio test pane is excluded from agent figures and verdicts; a test-only agent is not listed. This also applies to the new breadth/reach and growth figures. See [turn-counting rules](Copilot#how-a-copilot-studio-agents-turns-are-counted), including the historical-data limitation.

### Licence opportunities

Unlicensed users ranked by how strong the case for a licence is, each with a written justification you can paste into a request. Unlike the licensed list, the justification genuinely differs per person.

![The Licence opportunities tab, ranked by business case with the strongest first](media/copilot-adoption-tab-opportunities.png)

> **The Justification column sits off the right-hand edge.** This table is wider than the panel holding it, so at a typical window width the justification is only reachable by scrolling the table sideways — and it is squeezed into a narrow column when you get there, which is what makes the rows so tall. It is written out in full in the **Export CSV** and in the Excel report, so exporting is usually the faster way to read it.

![The Justification column, revealed by scrolling the table to the right](media/copilot-adoption-opportunities-justification.png)

### How this is calculated

Every formula, with worked examples and the full list of SKUs that were and were not counted as Copilot licences. Send sceptics here.

Each method is its own expandable section. Below, *How the engagement score is calculated* is expanded to show the weightings, the formula and a worked example:

![How this is calculated, with the engagement score section expanded to show its formula and a worked example](media/copilot-adoption-tab-method.png)

---

## Three things people actually use it for

### 1. A licence reclaim review before renewal

1. Set the period to **Last 90 days** — a longer window is fairer before taking a licence away.
2. Note **Reclaimable licences** on the Overview.
3. **Licensed users** → filter band **Never used** → export. These have produced nothing; confirm the licence is needed.
4. Filter band **Dormant** → export. These tried Copilot and stopped — worth a conversation before you reclaim.
5. Tick **Disabled accounts only** → export. Reclaim these immediately.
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
4. Compare. The **Report** sheet in each file records the period and every threshold used, so you can prove the two are comparable.

> **Check the thresholds match.** The tuning is adjustable. If someone changed a band boundary between the two runs, "adoption went up" might just mean the bar moved. Both files record what they used.

> **Forgot the "before" file?** A past date range can recreate it afterwards, for example the calendar quarter before the programme against the one after. It is only as good as the licence history behind it, though: a period before licence history began is approximate, and a past range has no named lists. See [Choosing the reporting period](#choosing-the-reporting-period).

---

## Reading the charts

| Chart | Read it as | Common misreading |
|---|---|---|
| **Gauges** | The rate against a judgement scale | The bands are deliberately stepped, not a gradient — 41% and 43% are the same verdict |
| **Funnel** | Each stage is a subset of the one above. The % is conversion from the stage *immediately above*, not from the top | A healthy 90% following a terrible 40% is still a good step |
| **Habit tiles** | Of the people who use Copilot, how often | Percentages are of **active** users, not of all licences. Never-used licences are in the reclaim figure |
| **Engagement mix** | The whole licensed population in six exclusive bands | — |
| **Treemap** | Area = share of interactions | Counts interactions, not people. One heavy user can dominate a surface |
| **Frequency vs intensity** | Position, with your own medians as the dividing lines | The lines are *your* medians, not industry targets. Bubble **area** is licences |
| **Radar** | The *shape* of engagement, typical user vs your champions | The gap between the outlines is the finding, not their size |
| **Concentration** | How much of all activity each cohort accounts for | Only active users are ranked |
| **Stacked area** | Total volume and its composition | Only the bottom band sits on a flat baseline, so only it reads precisely |

---

## The Excel report

The **Excel report** button exports the whole thing: a sheet for each part of the report, with **live, editable Excel charts** bound to the cells — not pictures. You can re-plot, re-theme, and paste them into a board deck. For a past date range, the file has no per-person sheets, and its name and method sheet carry the dates; see [Exports and printing](#exports-and-printing).

| Sheet | Use |
|---|---|
| **Report** | What this file is: period, imports used, **every threshold**, and any warnings. Read this first when comparing two files |
| Headline figures, Adoption funnel, Engagement | The executive numbers |
| Weekly trend | Six months of history regardless of the period you chose |
| Departments and apps | Every segment breakdown |
| Agents, Unlicensed usage | The two populations Microsoft cannot show you |
| Enablement plan | The size of each job |
| Licensed users, Licence opportunities | The full lists, auto-filtered |
| Seat holders time saved | The modelled hours seat holders' Copilot actions may be saving, with the credits used and the band and department breakdowns |
| How this is calculated | Every formula, and the SKU classification |

---

## Changing the score weights and adoption levels

**Upcoming release.** Stable build 1850 has no tenant settings editor. This section describes the six controls added by the Framework release, not every setting proposed in #683/#684.

An administrator can tune two things for the whole tenant from **Administration → Manage → Copilot Adoption settings**. The page needs the **Administration** permission (the `Portal.Administration` app role — see [Portal permissions](Portal%20Permissions)); readers of the report do not need it.

| Setting | Default | Rule |
|---|---|---|
| **Frequency / depth / breadth weights** | 50% / 30% / 20% | Whole percentages from 0 to 100 that must add up to exactly 100 |
| **Developing / Established / Champion thresholds** | 25 / 50 / 75 | Whole scores with 1 ≤ Developing < Established < Champion ≤ 100. Trialling is everything below Developing |

Nothing else is configurable here. The Established threshold is also the "habitual users" line, so moving it moves the habit rate. Cowork tiers keep their own fixed thresholds, but because they are applied to the engagement score, changing the weights can still move someone between Cowork tiers.

**When a change applies.** On the **next** report or export requested on **any** web server — there is no propagation delay, and no restart. A report already open in a browser keeps the settings it was calculated with until it is refreshed. **Reset to defaults** puts all six values back to 50/30/20 and 25/50/75.

**How readers can tell.** While any value differs from its default, every tab of the report shows a banner with the values in use and the defaults; the **How this is calculated** tab always says which settings it documents; and the Excel export's *Settings* sheet notes each customised value with its default. The report never names who made the change.

**History.** The page lists the last 50 changes: when, who (the administrator's sign-in name), and the old and new value of each field. Two administrators saving at the same moment cannot overwrite each other: one save wins and the other is told *"Another administrator changed these settings while you were editing. Reload to see their changes, then try again."* — so every history entry's old values are exactly what was in force before it.

**Where they are stored.** In `AnalyticsState`, partition **`CopilotAdoptionSettings`**, row **`Current`** (the `Storage` connection string). There is no database change. Without a Storage connection string the editor shows defaults read-only and refuses to save. If configured storage cannot be read, the report **refuses** with *"The Copilot Adoption score settings couldn't be read, so this report isn't available right now."* (HTTP 503, code `copilotAdoptionSettingsUnavailable`) instead of quietly using defaults. Fix Table access and refresh. Prefer **Reset to defaults** to deleting `Current`: deleting that row also loses the change history.

**Anonymous usage statistics are not affected.** If usage statistics are enabled, the weekly anonymised adoption figures are always calculated with the default weights and thresholds so that they mean the same thing for every tenant; on a tenant with customised settings they can differ from what the report shows.

---

## Glossary

| Term | Meaning |
|---|---|
| **Licensed users** | People holding at least one SKU classified as a Microsoft 365 Copilot licence. The true licence count |
| **Analysed / scored users** | The licensed users this run actually scored. The same as above unless a very large tenant hit the analysis row cap — every rate is of *this* number, and the page says so when they differ |
| **Active** | At least one Copilot interaction in the period. A deliberately low bar |
| **Habitual** | Engagement at or above the Established threshold (50 by default) — Copilot is part of the working week. **This is the figure that tracks value.** Note it is the *weighted* score, not simply "opens it often" |
| **Dormant** | Used Copilot before this period, but not once inside it. Needs a conversation |
| **Never used** | No Copilot activity at all in the history window. Needs onboarding, or the licence back |
| **Reclaimable licences** | Dormant + never used |
| **Engagement score** | 0–100 from frequency (50%), depth (30%) and breadth (20%) by default, each capped. An administrator can change the weights |
| **Bands** | By default Champion 75+, Established 50+, Developing 25+, Trialling below that. An administrator can change the three thresholds |
| **How often people open Copilot** | Infrequent 1–5, Moderate 6–10, Frequent 11–19, Daily 20+ **active days a month**. Unweighted — deliberately a different measure from "habitual", so the two can be compared |
| **Breadth** | How many different Copilot surfaces (Teams, Word, Outlook, Chat…) someone uses |
| **Business case score** | 0–100 for an unlicensed user. Already using Copilot Chat is worth the most, because it is evidence rather than inference |
| **Time already saved by seat holders** | Modelled hours a month that the Copilot actions of people who already hold a licence may be saving. A range, in hours only, and never added to the licence or Cowork estimates |
| **Cowork** | Microsoft 365 Copilot Cowork. Only shown if actually detected. Counted as **interactions** from the Copilot audit log, never as tasks: Microsoft's per-user Cowork usage report has no API, so the tool doesn't import it |

---

## Warnings you might see

| Warning | What it means | What to do |
|---|---|---|
| *"No licence information has been imported"* | The user metadata import has not run | Enable it; the tool cannot work without it |
| *"Neither the Copilot audit import nor Microsoft's usage report has data"* | Every user will look unused | Check **Health** before acting on anything here |
| *"The Copilot audit import has no data … figures come from Microsoft's report"* | Falling back. That report covers Microsoft's window, not yours, and excludes unlicensed use | Treat unlicensed figures as unavailable, not as zero |
| *"This tenant has 'concealed user information' enabled"* | Microsoft's per-user report returns hashed identities | Audit-derived figures are unaffected — this is why the audit import matters |
| *"only N users could be analysed"* | A very large tenant hit the row cap | Rates describe those N users, **not** the whole tenant. Do not quote them as tenant-wide |
| *"Could not load …"* | One query failed; the rest of the report is fine | The named chart is missing. Check Health, then retry |
| *"Licence assignment history is not available yet …"* or *"Licence assignment history starts on …"* | A past date range is scored against today's seat holders, or partly reconstructed from the first licence refresh | Read its seat holders as approximate. See [Choosing the reporting period](#choosing-the-reporting-period) |
| *"This period does not end today …"*, *"… are today's values …"* or *"The agent inventory remains an as-of-now view …"* | Shown for every past date range | Expected. Choose a rolling period to see named lists |

---

## FAQ

**Why is my adoption rate 100% but habit rate near zero?**
Everyone opened Copilot at least once and almost nobody kept using it. This is the most common and most expensive pattern, and it is exactly what the adoption rate on its own conceals.

**Why do the numbers differ from the Microsoft 365 admin centre?**
Different sources and windows. This tool primarily uses the Copilot audit log, matching your chosen period exactly and including unlicensed users; Microsoft's dashboard uses its own aggregation window and licensed users only. The **How this is calculated** tab names the source for every figure.

**Why is a Copilot-branded SKU not counted as a Copilot licence?**
Microsoft ships Copilot-branded products that are not a Microsoft 365 Copilot licence — Copilot Studio, Copilot for Sales. Counting them would inflate the licensed population and make adoption look worse than it is. Every SKU found is listed under **How this is calculated**, including the excluded ones.

**Someone is on the "never used" list but says they use Copilot daily.**
Check the audit import in **Health**, and whether they hold a licence at all — heavy Copilot *Chat* use without a licence appears under **Unlicensed usage**, not in the licensed list.

**Can I change the thresholds?**
The engagement-score weights and the Developing / Established / Champion thresholds, yes — an administrator can change them for the whole tenant; see [Changing the score weights and adoption levels](#changing-the-score-weights-and-adoption-levels). Everything else (active-day targets, the *how often* buckets, reclaim rules, Cowork tiers) is fixed in the analysis options. Every screen quotes the values actually used, and two Excel snapshots are only comparable when both used the same values, which is why each file records them.

**Why does the agent list not show an agent I know exists?**
Agents appear only once they have been *used*. An agent built but never run is invisible here — and to everyone else. An agent that has only been tried in the Copilot Studio test pane is not listed either: that is its maker testing it, not anyone using it.

**Why did an agent's interaction count drop after upgrading?**
A turn with a Copilot Studio agent in Microsoft 365 Copilot used to count twice, because it is audited twice. It now counts once, for interactions imported after the upgrade (and the few days before it that the importer re-reads). See [how a Copilot Studio agent's turns are counted](Copilot#how-a-copilot-studio-agents-turns-are-counted).

**Can I put a money value on the time saved?**
Not in the tool. Every modelled figure on the page is in hours, because pricing a modelled saving needs an hourly rate the product can't evidence. The estimates are also never added together: time already saved by seat holders, the licence estimate and the Cowork estimate each answer a different question.

---

## Related pages

**The Copilot section**

- [Copilot analytics](Copilot) — what Copilot data is collected, and when
- [Copilot Adoption Tool](Copilot%20Adoption%20Tool) — the specification and design principles
- [Leadership comparison](Copilot%20Adoption%20Leadership%20Comparison) — upcoming optional comparison of one admin-named group with the tenant; totals only, with cohort and complement suppression
- [Agent costs](Agent%20Costs) — what your Copilot Studio agents cost, and what they were charged for

**Elsewhere**

- [Monitoring](Monitoring) and [Health alerts](Health%20Alerts) — checking the imports are running
