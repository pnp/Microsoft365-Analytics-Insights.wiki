[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Workbook Reference**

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

**Optional leadership failure handling in 1852:** the independently refreshed comparison has one ten-second storage-read deadline. A timeout or unreadable state produces `unavailable` / `stateUnavailable` with comparison figures withheld, not a failed completed tenant summary or workbook. Request cancellation still propagates. By contrast, mandatory score-settings failure refuses the report with **503** / `copilotAdoptionSettingsUnavailable`. See [leadership availability](Copilot%20Adoption%20Leadership%20Comparison#when-the-comparison-is-hidden) and [score-settings safeguards](Optional%20Services%20Configuration#copilot-adoption-tenant-settings); neither behaviour changes metric formulas.

Because the writer is hand-rolled, `CopilotAdoptionWorkbookTests` generates a real workbook from synthetic data on every build and asserts that it is a valid OPC package, that every part is well-formed XML, that no relationship is broken, that the charts reference cell ranges, that Greek text and ampersands survive, and that numbers are written invariantly even under a `de-DE` culture. A malformed part reaches a customer as "Excel found unreadable content" with no indication of the cause, so this is not optional coverage.

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Screen Reference](Copilot%20Adoption%20Screen%20Reference) · [Next: Copilot Adoption Capability Comparison](Copilot%20Adoption%20Capability%20Comparison)
