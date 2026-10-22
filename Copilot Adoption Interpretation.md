[Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) → **Copilot Adoption Interpretation**

## Glossary

| Term | Meaning |
|---|---|
| **Licensed users** | People holding at least one SKU classified as a Microsoft 365 Copilot licence. The true licence count |
| **Analysed / scored users** | The licensed users this run actually scored. The same as above unless a very large tenant hit the analysis row cap — every rate is of *this* number, and the page says so when they differ |
| **Active** | At least one Copilot interaction in the period. A deliberately low bar |
| **Habitual** | Engagement at or above the Established threshold (50 by default). A weighted behavioural indicator, not measured productivity or value |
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
| *"Licence assignment history is not available yet …"* or *"Licence assignment history starts on …"* | A past date range is scored against today's seat holders, or partly reconstructed from the first licence refresh | Read its seat holders as approximate. See [Choosing the reporting period](Copilot%20Adoption%20User%20Guide#choosing-the-reporting-period) |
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
**Yes: 1854 exposes 33 governed fields**, including engagement targets, habit buckets, opportunity/Cowork decisions, agent lifecycle, reclaim grace and segment privacy as well as weights/bands. See [Copilot Adoption Settings](Copilot%20Adoption%20Settings) for defaults, validation and seat-impact confirmation. Activation windows and row/performance caps are not editable. Screens/workbooks quote effective rules; two snapshots are comparable only when those rules match.

**Why does the agent list not show an agent I know exists?**
Agents appear in the **usage inventory** only after observed use. An agent built but never run, or only tested by its maker in the Studio test pane, is not listed as adoption usage. The separate optional [Agent 365 Package Catalog](Agent%20365%20Package%20Catalog) can describe packages that exist; it is not proof they ran or were billed. Check scope/history/caps before concluding an agent is absent.

**Why did an agent's interaction count drop after upgrading?**
A turn with a Copilot Studio agent in Microsoft 365 Copilot used to count twice, because it is audited twice. It now counts once, for interactions imported after the upgrade (and the few days before it that the importer re-reads). See [how a Copilot Studio agent's turns are counted](Copilot%20Agent%20Evidence#how-a-copilot-studio-agents-turns-are-counted).

**Can I put a money value on the time saved?**
Not in the tool. Every modelled figure on the page is in hours, because pricing a modelled saving needs an hourly rate the product can't evidence. The estimates are also never added together: time already saved by seat holders, the licence estimate and the Cowork estimate each answer a different question.

---

## Related pages

**The Copilot section**

- [Copilot analytics](Copilot) — what Copilot data is collected, and when
- [Copilot Adoption Tool](Copilot%20Adoption%20Tool) — the specification and design principles
- [Leadership comparison](Copilot%20Adoption%20Leadership%20Comparison) — optional comparison added in 1852 of one admin-named group with the tenant; totals only, with cohort and complement suppression
- [Agent costs](Agent%20Costs) — what your Copilot Studio agents cost, and what they were charged for

**Elsewhere**

- [Monitoring](Monitoring) and [Health alerts](Health%20Alerts) — checking the imports are running

---

[Return to Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) · [All topics in this guide](Copilot%20Adoption%20User%20Guide#guide-topics)

[Previous: Copilot Adoption Settings](Copilot%20Adoption%20Settings)
