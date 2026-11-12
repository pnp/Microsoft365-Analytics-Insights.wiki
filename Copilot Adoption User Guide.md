<a id="guide-topics"></a>
This guide is for **Copilot programme leads**: the people who decide who keeps a Microsoft 365 Copilot licence, who should get one, and where to spend enablement effort. It shows you how to answer those questions with the **Copilot Adoption** page in the portal, starting with what to check before you trust the figures.

> **Start here: pick your path**
>
> - **Programme leads:** this page, then [Tabs](Copilot%20Adoption%20Tabs) for what each tab shows, [Interpretation](Copilot%20Adoption%20Interpretation) for how to read the figures and warnings, and [Reviews and exports](Copilot%20Adoption%20Reviews%20and%20Exports) for how to act on them.
> - **Administrators:** [Setup](Copilot%20Adoption%20Setup) for the imports, permissions and data checks, then [Settings](Copilot%20Adoption%20Settings), [Leadership comparison](Copilot%20Adoption%20Leadership%20Comparison) and [Troubleshooting](Copilot%20Adoption%20Troubleshooting).
> - **Checking the method:** the [specification](Copilot%20Adoption%20Specification), the [metrics reference](Copilot%20Adoption%20Metrics%20Reference) and the [sources and outputs reference](Copilot%20Adoption%20Sources%20and%20Outputs%20Reference).
> - **Comparing with Microsoft's research:** [Work Trend Index](Work%20Trend%20Index).

**Where to find it:** open **Insights → Copilot → Copilot Adoption**, or `#/insights/copilot-adoption` after the portal address. Administration is a separate area; navigation availability depends on enabled sources and your roles.

The current tabs are **Executive view**, **Analyst view**, **Licensed users**, **Cowork**, **Unlicensed usage**, **Agents**, **Licence opportunities** and **How this is calculated**; [Tabs](Copilot%20Adoption%20Tabs) describes each one. Licensed users is hidden without See PII; other tabs retain their aggregates and hide named lists where required.

![The portal, with Copilot Adoption in the Insights navigation](media/copilot-adoption-portal-landing.png)

*Screenshots on these pages use fictional people, agents and figures. They show the layout of the released portal, not results from a real tenant.*

**On this page:** [What this tool is for](#what-this-tool-is-for) · [Before you start](#before-you-start) · [Your first fifteen minutes](#your-first-fifteen-minutes) · [Choosing the reporting period](#choosing-the-reporting-period) · [Narrowing the page with the filter bar](#narrowing-the-page-with-the-filter-bar)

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

The tool needs data. Check **Administration → Service health** (needs the Administration permission) if anything looks empty. An administrator can confirm what each import has actually stored with the checks in [Copilot Adoption Setup → Check that the data is arriving](Copilot%20Adoption%20Setup#check-that-the-data-is-arriving).

| Import | What you lose without it |
|---|---|
| **User metadata** (licences, department, job title, manager, account status) | Everything. Without licence assignments there is no licensed population and no denominator |
| **Copilot audit log** (`Audit.General` → Copilot) | Per-user engagement, unlicensed Copilot Chat use, per-app breakdown, agents, and the weekly trends. This is the important one |
| **Microsoft Copilot usage report** | A fallback for per-user activity if the audit import is unavailable. Covers licensed users only |
| **Microsoft 365 usage reports** (Teams / Outlook / SharePoint / OneDrive) | The ability to find heavy Microsoft 365 users who have never had a Copilot licence |

If an import is missing the page still works — it tells you what it could not calculate rather than showing a silently wrong number.

**Parts of the page show individual people, and need the See PII permission** (the `Portal.SeePII` app role): the **Licensed users** tab, the people lists for licence opportunities and Cowork readiness, their CSV exports, the *Direct manager* breakdown, the page-wide user filter and the per-person sheets of the Excel report. Without it you see the aggregate figures, and the page says where individual details are hidden. See [Portal permissions](Portal%20Permissions).

> **Expect a delay.** Copilot events reach the Activity API roughly **2–3 days** after they happen, and Microsoft's usage reports are published a few days in arrears. "Yesterday" is never complete.

**The first run of each period is slow.** The analysis reads a lot of audit history and is then cached, so the first load after choosing a new period takes noticeably longer than the second. **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #858](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/858)): while it runs, a card shows how many of the analysis stages have finished and which are still loading, and if a stage fails it offers **Retry failed analysis**. See [Troubleshooting → Loading progress and retrying a failed analysis](Copilot%20Adoption%20Troubleshooting#loading-progress-and-retrying-a-failed-analysis).

---

## Your first fifteen minutes

The period selector and **Excel report** button sit top right; under them, the [filter bar](#narrowing-the-page-with-the-filter-bar) narrows the whole page to some people. Start with **Executive view** for the summary and **Analyst view** for detailed charts and SQL. Read the selected dates and coverage before interpreting a synthetic example.

![The Copilot Adoption page: period selector, Excel report button, tab strip, headline cards and the Where you stand gauges](media/copilot-adoption-adoption-top.png)

1. Open **Copilot Adoption → Executive view**. Start with **Last 28 days**, but read the dates and source warnings: matching a period length does **not** make audit interactions equal Microsoft's prompts or align their refresh dates.
2. Read the cards labelled **Reclaimable licences** and **Habitual users**. They describe seats and engagement, not currency or measured productivity; do not rely on colour alone.
3. Look at the two **gauges**. If adoption is high but habit is low, everybody opened Copilot once and stopped — a very common and very expensive pattern.
4. Scroll to the **adoption funnel** and find the biggest single drop. That is where your effort goes.
5. Open the **Enablement plan** card. It tells you how many people need each kind of intervention.
6. Go to **Licensed users**, which lists the least engaged first. Filter **All reclaim tiers** to **Certain reclaim** and select **Export CSV**, then do the same for **Probable reclaim**. That is your reclaim conversation. (Needs **See PII**.) Before acting, check when each Probable seat's licence was assigned: the grace period that keeps new people out of **Probable** counts from when their account was created, not from the licence. See [Reclaim tiers](Copilot%20Adoption%20Metrics%20Reference#reclaim-tiers).
7. Go to **Licence opportunities**, tick **Recommended only**, and export. That is your purchase or reallocation case. (Needs **See PII**.)

Anywhere a number surprises you, click the small **ⓘ** next to it. It tells you what the number means, how it was calculated, the formula, and which import it came from.

---

## Choosing the reporting period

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
- **The agent inventory is today's.** It covers the same number of days, ending today. **Since Stable 1859** ([PR #821](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/821)), *Active agents*, agent interactions and *Interactions per agent user* describe the range itself, read from the Copilot audit log. If the audit log holds nothing for the range, they are blank, with a warning, rather than taken from the inventory. Builds before 1859 work those three figures out from the inventory too, so they don't describe the range: they mix it with the latest weeks.
- **No named lists.** The person lists are hidden, even for readers with See PII: the Licensed users list, **Candidates** on the **Licence opportunities** tab, **People to enable** on the **Cowork** tab, and the manager roll-up. Everything else on those tabs stays: the time-saved section on Licensed users, the licence time-saved estimate on Licence opportunities, and Cowork's time saved, readiness and rollout plan. Where a list would be, a reader with See PII sees a note saying the period hides it; a reader without See PII sees the usual See PII note, and the page's warnings give the period as the reason. The lists' CSV exports are refused, and the Excel report leaves out its per-person sheets. The counts on the Executive and Analyst views stay. Named lists would show people and managers as they are today against activity from the past, so choose a rolling period to act on named people.

The page shows these warnings for a past range:

| Warning | What it means |
|---|---|
| *"This period does not end today, so named reclaim and recommendation lists and their exports are hidden. Counts remain visible; named action lists are only shown for periods ending today."* | Always shown for a past range |
| *"Department, manager, country, office, company, account status and reclaim exclusions are today's values, not historical values for the selected period."* | Always shown for a past range |
| *"The agent inventory remains an as-of-now view even when the reporting period is historical."* | Always shown for a past range. **Since Stable 1859** ([PR #821](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/821)): it names what is as of now (the agents listed, their health verdicts and agent use by department) and says that active agents, agent users and interactions per agent user describe the selected period |
| **Since Stable 1859** ([PR #821](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/821)): *"The Copilot audit log holds nothing for this period, so its active agents, agent interactions and interactions per agent user are left blank …"* | The range is older than the Copilot audit history the solution holds, so those figures show a dash with *Not measured for this period* |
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
- Scripts can ask for a past range too; see [Metrics reference → The reporting period](Copilot%20Adoption%20Metrics%20Reference#37-the-reporting-period-rolling-windows-and-past-date-ranges).

---

## Narrowing the page with the filter bar

Under the period controls, the filter bar decides whose figures the whole page shows, on every tab. It has up to two parts:

- **Your administrator's conditions.** If a portal administrator has set a [report filter](Report%20Filter), its conditions come first, labelled **Set by your administrator**. They narrow every figure for every reader, and you can't remove them. See [Report filter → What readers see](Report%20Filter#what-readers-see).
- **Your own filter**, which needs **See PII**. With no conditions, the bar says *Showing everyone*. **Add filter** adds a condition on a directory attribute, such as department, country or region, company, email domain, manager or management chain, or on one of your [custom organisation types](Portal%20Administration). Each condition shows as a pill: select it to change it, or remove it, and **Clear all** goes back to everyone. The connector between two pills chooses AND or OR. OR groups are drawn as boxes, and a sentence under the pills then reads the filter back. It's the same editor as the report filter's: see [Report filter → Build the filter](Report%20Filter#build-the-filter) for the operators, how AND and OR combine, and the limit of 25 conditions.

**What a filter changes**

- **Every figure is worked out again for the people the filter matches**, rather than rows being hidden. The page doesn't read the audit history again for this: it re-scores the period's cached analysis for those people, so a new filter usually shows sooner than a new period.
- **A *Filtered:* banner above the figures** says who they describe and how much of the tenant that is, for example *The figures below cover 312 of the tenant's 4,210 Copilot licence holders, not the whole tenant.* Its **Clear filter** link removes your own conditions; the administrator's stay.
- **Some sections can't be narrowed**, because they come from totals with no per-person detail: Copilot use by app, the resource-type breakdown, the weekly trend, the agent inventory, purchased and unassigned seats, the Copilot Studio capacity snapshot, and Microsoft's usage-report figures. Under your own filter they stay tenant-wide, and the banner names them. Under the administrator's report filter they aren't shown at all, because they describe the whole organisation.
- **The [leadership comparison](Copilot%20Adoption%20Leadership%20Comparison#when-the-comparison-is-hidden) is shown only for the whole tenant.**
- **The Excel report, the CSV exports and printouts follow the filter.** The workbook's *Report* sheet describes it (see [Reviews and exports → The Excel report](Copilot%20Adoption%20Reviews%20and%20Exports#the-excel-report)), and a printout's header says *Filtered*. Compare two exports only if they were made with the same filter.

**Sharing a filtered view.** Your filter is kept in the page's address, so you can bookmark the page or send the link. Someone without See PII who opens it sees *The filter in this link was not applied*, with figures for everyone the report covers.

**To look at one email domain,** use **Filter** on its row in [Adoption by email domain](Copilot%20Adoption%20Tabs#adoption-by-email-domain), on the Executive or Analyst view.

**Without See PII** there's no filter of your own, because a narrow enough filter can single out a handful of people. You still see the administrator's conditions, if any. See [Portal permissions](Portal%20Permissions).

---

**Next:** [Copilot Adoption Tabs](Copilot%20Adoption%20Tabs): what each tab shows, and what to do with it.

**Programme leads' path:** **User guide** → [Tabs](Copilot%20Adoption%20Tabs) → [Interpretation](Copilot%20Adoption%20Interpretation) → [Reviews and exports](Copilot%20Adoption%20Reviews%20and%20Exports)
