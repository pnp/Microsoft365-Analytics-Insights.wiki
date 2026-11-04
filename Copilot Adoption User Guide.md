<a id="guide-topics"></a>
**In this section:** [Charts Guide](Copilot%20Adoption%20Charts%20Guide) · [People Guide](Copilot%20Adoption%20People%20Guide) · [Agents Guide](Copilot%20Adoption%20Agents%20Guide) · [Reviews and Exports](Copilot%20Adoption%20Reviews%20and%20Exports) · [Settings](Copilot%20Adoption%20Settings) · [Interpretation](Copilot%20Adoption%20Interpretation)

How to use the **Copilot Adoption** area of the admin site to decide who should keep a Microsoft 365 Copilot licence, who should get one, and where to spend your enablement effort.

> **Release status: written for Stable 1854; later releases build on it (see the [latest stable release](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/latest)).** The practical walkthrough covers the released portal, including [governed settings](Copilot%20Adoption%20Settings) and [one-person licence diagnostics](User%20Licence%20Diagnostics). Screenshots illustrate the released UI with synthetic data; they do not prove backend imports, refreshes, model accuracy or deployment acceptance.

> This is the practical guide. If you want to know *why* the tool is designed the way it is, or you are adding a feature to it, read [Copilot Adoption Tool](Copilot%20Adoption%20Tool) instead — that page is the specification.

For the research-to-operator view, see [Work Trend Index](Work%20Trend%20Index): which questions this solution can investigate, how each metric works, and where tenant analytics cannot reproduce Microsoft's global telemetry or survey findings.

> **About the screenshots.** Captures use the exact released React UI with **local fictional fixtures**, not a deployed backend. Names, agents and figures are synthetic; pictures illustrate layout, not end-to-end processing, persistence or tenant operational acceptance.

**Where to find it:** open **Insights → Copilot → Copilot Adoption**, or `#/insights/copilot-adoption` after the portal address. Administration is a separate area; navigation availability depends on enabled sources and your roles.

The current tabs are **Executive view**, **Analyst view**, **Licensed users**, **Cowork**, **Unlicensed usage**, **Agents**, **Licence opportunities** and **How this is calculated**. Licensed users is hidden without See PII; other tabs retain their aggregates and hide named lists where required.

![The portal, with Copilot Adoption in the Insights navigation](media/copilot-adoption-portal-landing.png)

---

## Contents

- [What this tool is for](#what-this-tool-is-for)
- [Before you start](#before-you-start)
- [Your first fifteen minutes](#your-first-fifteen-minutes)
- [Choosing the reporting period](#choosing-the-reporting-period)
- [The tabs](Copilot%20Adoption%20Charts%20Guide#the-tabs)
- [Using the Stable 1852 additions](Copilot%20Adoption%20Reviews%20and%20Exports#using-the-stable-1852-additions)
- [Three things people actually use it for](Copilot%20Adoption%20Reviews%20and%20Exports#three-things-people-actually-use-it-for)
- [Pairing usage with an employee survey](Copilot%20Adoption%20Reviews%20and%20Exports#pairing-usage-with-an-employee-survey)
- [Reading the charts](Copilot%20Adoption%20Charts%20Guide#reading-the-charts)
- [The Excel report](Copilot%20Adoption%20Reviews%20and%20Exports#the-excel-report)
- [Changing the score weights and adoption levels](Copilot%20Adoption%20Settings#changing-the-score-weights-and-adoption-levels)
- [Glossary](Copilot%20Adoption%20Interpretation#glossary)
- [Warnings you might see](Copilot%20Adoption%20Interpretation#warnings-you-might-see)
- [FAQ](Copilot%20Adoption%20Interpretation#faq)

---

## What this tool is for

Two questions, and deliberately no others:

1. **Who is paying for a Copilot licence they are not using?**
2. **Who would benefit from a licence they do not have?**

Everything on the page serves one of those, or justifies a number that does.

**It is not** a general Copilot usage report. If you want prompt volumes, key phrases, sentiment or agent chatter for their own sake, use **Insights → Copilot → Usage** (the *Copilot usage* report), **Insights → Copilot → Prompt insights** (prompt categories, key phrases, sentiment and languages) and **Insights → Agents**.

**It is not an employee-performance score.** Use named lists only for authorised licence or enablement reviews. A usage count, engagement score or modelled hour is not evidence of an individual's productivity or the quality of their work.

---

## Before you start

The tool needs data. Check **Administration → Service health** (needs the Administration permission) if anything looks empty. An administrator can confirm what each import has actually stored with the checks in [Copilot Adoption permissions → Check that the data is arriving](Copilot%20Adoption%20permissions#check-that-the-data-is-arriving).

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

The period selector and **Excel report** button sit top right. Start with **Executive view** for the summary and **Analyst view** for detailed charts and SQL. Read the selected dates and coverage before interpreting a synthetic example.

![The Copilot Adoption page: period selector, Excel report button, tab strip, headline cards and the Where you stand gauges](media/copilot-adoption-adoption-top.png)

1. Open **Copilot Adoption → Executive view**. Start with **Last 28 days**, but read the dates and source warnings: matching a period length does **not** make audit interactions equal Microsoft's prompts or align their refresh dates.
2. Read the cards labelled **Reclaimable licences** and **Habitual users**. They describe seats and engagement, not currency or measured productivity; do not rely on colour alone.
3. Look at the two **gauges**. If adoption is high but habit is low, everybody opened Copilot once and stopped — a very common and very expensive pattern.
4. Scroll to the **adoption funnel** and find the biggest single drop. That is where your effort goes.
5. Open the **Enablement plan** card. It tells you how many people need each kind of intervention.
6. Go to **Licensed users**, which lists the least engaged first. Filter **All reclaim tiers** to **Certain reclaim** and select **Export CSV**, then do the same for **Probable reclaim**. That is your reclaim conversation. (Needs **See PII**.) Before acting, check when each Probable seat's licence was assigned: the grace period that keeps new people out of **Probable** counts from when their account was created, not from the licence. See [Reclaim tiers](Copilot%20Adoption%20Scoring%20Reference#reclaim-tiers).
7. Go to **Licence opportunities**, tick **Recommended only**, and export. That is your purchase or reallocation case. (Needs **See PII**.)

Anywhere a number surprises you, click the small **ⓘ** next to it. It tells you what the number means, how it was calculated, the formula, and which import it came from.

---

## Choosing the reporting period

Historical date ranges are available in the current stable release. Earlier builds offered only rolling periods.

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
- Scripts can ask for a past range too; see [Copilot Adoption Tool → The reporting period](Copilot%20Adoption%20Period%20Reference#37-the-reporting-period-rolling-windows-and-past-date-ranges).

---
