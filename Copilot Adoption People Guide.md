[Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) → **Copilot Adoption People Guide**

Screenshots use the released UI with local fictional fixtures, not real people or a deployed backend. Named rows require See PII; local examples do not establish import, Graph or persistence results.

### Licensed users

Everyone holding a Copilot licence, with their engagement score, band, and a recommended action tag.

Search by name, email, department, job title or manager, and filter by engagement band, **recommended action**, **reclaim tier** (**All reclaim tiers**, **Certain reclaim**, **Probable reclaim**, **Review before reclaim** or **Excluded from reclaim**; see [Reclaim tiers](Copilot%20Adoption%20Scoring%20Reference#reclaim-tiers)), **Cowork users only** or **Disabled accounts only** — a disabled account still holding a Copilot licence is the easiest reclaim there is. The list opens with the least engaged first, and every column sorts from its header. Expand a row (or select **Expand all**) for the full assessment: where the signal came from, apps, Cowork, the reclaim tier and its reason, and the score's components. Sorting and filtering happen server-side, and **the CSV export contains the same filtered, sorted list**: every page of it, up to 100,000 rows, not just the page on screen.

Arriving here by clicking a row of the enablement plan pre-sets the action filter. It is a normal filter in the toolbar, so you can widen it, narrow it further, or clear it.

![The Licensed users tab: filters, engagement score, band and recommended action per user](media/copilot-adoption-tab-licensed.png)

#### Time already saved by seat holders

The section **Seat holders' time saved (modelled)**, above the list, answers a budget-planning question about seats already bought. It is a model, not measured time returned.

It counts the Copilot actions that seat holders took in the period, from the Copilot audit log, restates them as a 28-day month, and multiplies each by a time credit:

| Copilot action | Default credit |
|---|---|
| Outlook | 6 minutes per action |
| Word, PowerPoint and Excel | 6 minutes per action |
| Teams meetings | 30 minutes per **meeting** per person, however many prompts |
| Copilot Chat and other surfaces | 0 minutes: Microsoft has published no per-prompt credit, so these are counted and shown as uncredited actions |

The Outlook and document credits are Microsoft's own Copilot assisted-hours credits. Microsoft credits a meeting summary by the meeting's length, which the import doesn't reliably carry, so meetings get a fixed 30 minutes instead. Agent and Cowork activity is left out altogether; Cowork has its own estimate.

> **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)). Builds before 1856 could store one Teams meeting several times, and a person whose Copilot use in one meeting was linked to different copies got a meeting credit for each copy. The upgrade to 1856 merges the copies, so the **Teams meetings** figure, and the hours it adds, can go down afterwards. That's a correction, not lost data. See [Upgrade to Stable 1856 → Migration 003](Upgrade%20to%20the%20Next%20Release#migration-003-duplicate-teams-meeting-rows-are-removed).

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

People using Copilot Chat without a Microsoft 365 Copilot seat are a population in their own right. Microsoft's licensed-user report does not cover them. **Frequent** or **Daily** use is observed demand worth investigating; it does not tell you whether they were trained, encouraged to use it, or need every capability of a paid licence.

![Habit formation without a licence, using the same buckets as the licensed population](media/copilot-adoption-unlicensed-01-habit-formation-without-a-licence.png)

Two further cards show where that unlicensed demand is coming from — which surfaces it happens on, and which departments it sits in:

![Where unlicensed Copilot is used](media/copilot-adoption-unlicensed-02-where-unlicensed-copilot-is-used.png)

![Unlicensed use by department](media/copilot-adoption-unlicensed-03-unlicensed-use-by-department.png)

### Licence opportunities

Unlicensed users ranked by how strong the case for a licence is, each with a written justification you can paste into a request. Unlike the licensed list, the justification genuinely differs per person.

The tab opens with **Potential time back from licensing**, a modelled range of hours a month, and then has two sub-tabs:

- **Candidates**: the ranked list, which names people, so it needs **See PII**. Tick **Recommended only** to keep just the people above the recommendation score, or **Already using Copilot** for people already using Copilot Chat without a licence. Each candidate's **Justification** is in the row's detail: expand the row (**Show the full assessment**), or select **Expand all**. It is also written out in full in the **Export CSV** and the Excel report.
- **Time saved**: how the licensing estimate works, and the assumptions behind it (minutes saved per meeting, email and document, and the conservative share). You can change them for your own session, as for [time already saved by seat holders](#time-already-saved-by-seat-holders). This sub-tab opens first for readers without See PII.

![The Licence opportunities tab, ranked by business case with the strongest first](media/copilot-adoption-tab-opportunities.png)

![The Time saved sub-tab of Licence opportunities, below the Potential time back from licensing estimate](media/copilot-adoption-opportunities-justification.png)

*The minutes per meeting, email and document quoted in both captures are fixture values, not the product defaults (5 minutes per meeting, 0.5 per email and 1 per document).*

### Cowork

![Released Cowork tab with synthetic workload-readiness and modelled-time figures](media/copilot-adoption-cowork.png)

*Illustrative local fixtures only. These are not completed tasks, measured time savings or evidence that Cowork is funded.*

Read **observed use** separately from **predicted readiness**. Cowork use comes from audit interactions, not a count of tasks or autonomous runs. Readiness combines current engagement and workload evidence; a predicted candidate has not thereby been observed using Cowork.

The tab's **Time saved**, readiness/rollout sections and aggregate figures are available without named people. **People to enable** and its CSV require See PII and a rolling period. If exporting a spending-policy list, retain existing approved users and review the reasons; the analytics tool does not change the policy or license anyone.

The Cowork and licence forecasts are **modelled ranges of hours** with visible assumptions. Reader-entered assumptions stay in the browser tab and are carried into that reader's workbook; they are not tenant settings. The two forecasts and the seat-holder estimate must **never be added together**.

**Correction shipped in 1852:** the capacity block and any attributed credit rows on this tab are **Copilot Studio credit data**, not Cowork funding, usage, spending-policy headroom or a Cowork bill. Review actual Cowork billing in **Microsoft 365 admin center → Copilot → Cost Management**. See [Agent costs](Agent%20Costs%20Verification%20and%20Troubleshooting#microsoft-cowork) for Azure's separate pay-as-you-go limitations.

---

[Return to Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) · [All topics in this guide](Copilot%20Adoption%20User%20Guide#guide-topics)

[Previous: Copilot Adoption Charts Guide](Copilot%20Adoption%20Charts%20Guide) · [Next: Copilot Adoption Agents Guide](Copilot%20Adoption%20Agents%20Guide)
