[Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) → **Copilot Adoption Settings**

## Changing the score weights and adoption levels

**Stable build 1854 ships 33 governed fields**, extending the six weights/band thresholds introduced in 1852. Open **Administration → Copilot & reporting → Copilot Adoption settings** (`/admin/copilot-adoption-settings`). The editor requires **Administration** (`Portal.Administration`); report readers do not need that role. These are tenant-wide decision rules, not per-reader preferences or App Service settings.

![Released adoption settings editor populated with local synthetic defaults and governance controls](media/portal-copilot-settings.png)

*Illustrative local fixture: the picture does not prove a saved Azure Table version or a persisted rule change.*

## Plan a rule change

1. Agree the licence/enablement question and record the current settings version. Export a baseline workbook before changing rules.
2. Change one coherent group at a time. Review the page's 28-day active-day preview, default values and validation messages. A changed denominator/threshold can move people without any change in their usage.
3. If changing **seat-reclaim grace days**, explicitly confirm its effect on seat recommendations before saving. Resetting that field needs the same confirmation. The solution **never removes a licence automatically**.
4. Save, reload and check the version/history. If another administrator saved first, reload rather than overwriting their work.
5. Refresh the report and export a new workbook. Compare only like-for-like rules; do not present a score increase caused by a rule change as improved adoption.

## Engagement and habit controls

| Setting | Default | Rule |
|---|---|---|
| **Frequency / depth / breadth weights** | 50% / 30% / 20% | Whole percentages from 0 to 100 that must add up to exactly 100 |
| **Developing / Established / Champion thresholds** | 25 / 50 / 75 | Whole scores with 1 ≤ Developing < Established < Champion ≤ 100. Trialling is everything below Developing |
| **Frequency target ratio** (`frequencyTargetRatio`) | 0.6 | Target share of working days; used with working days per week |
| **Working days per week** (`workingDaysPerWeek`) | 5 | Scales expected active days, not actual days observed |
| **Depth target interactions per active day** (`depthTargetInteractionsPerActiveDay`) | 5 | Intensity target; not a task-completion target |
| **Depth minimum active days** (`depthMinActiveDays`) | 3 | Evidence needed for full intensity credit |
| **Breadth target apps** (`breadthTargetApps`) | 3 | Distinct supported app surfaces for full breadth credit |
| **Moderate / Frequent / Daily minimum active days** | 6 / 11 / 20 | Strictly ordered bucket boundaries; normalization remains fixed at 28 days |

At the defaults, a 28-day frequency target is `28 × 5/7 × 0.6 = 12` active days before applicable observation/seat-held-day adjustments. Habit buckets are **unweighted frequency**, not the weighted engagement bands. Moving Established changes the headline habit rate; changing a raw frequency bucket does not redefine Established.

## Licence, Cowork and agent decisions

| Controls | Defaults | Interpretation and safeguard |
|---|---|---|
| Opportunity recommendation score; proven-demand minimum active days | 50; 3 | Recommendation threshold and observed unlicensed Copilot demand |
| Opportunity weights: unlicensed Copilot / collaboration / email / documents | 35 / 25 / 20 / 20 | A separate percentage group, totalling exactly 100 |
| Cowork workload minimum score; fluency minimum score; regular-use minimum days | 50; 50; 3 | Independent readiness gates, not engagement-band thresholds |
| Cowork weights: collaboration / meetings / email / documents | 20 / 35 / 25 / 20 | Its own percentage group, totalling exactly 100 |
| Agent review inactivity; retirement inactivity; new-agent days; minimum users | 30; 90; 30; 3 | Review precedes retirement; newness is 1–118 days and shorter than retirement. Minimum users cannot be below three |
| Seat-reclaim grace days (`reclaimGraceDays`) | 30 | Saves/resets that change this require explicit seat-impact confirmation |
| Segment minimum (`minSeatsPerSegment`) | 5 | May increase, never below five seats; this is not a permission bypass |

All three weight groups are independent. The editor validates finite numeric targets, whole-number fields, ordered boundaries and supported ranges server-side as well as in the form. A rejected request is not a saved configuration: correct every validation error, then save again against the current version.

These rows account for **33 fields**: six original weights/bands, five engagement targets, three habit boundaries, six opportunity controls, seven Cowork controls, four agent controls, reclaim grace and segment minimum.

**Not editable:** history/query windows, row/performance caps, modelled-time coefficients, the 28-day habit normalization, and activation windows. **#683 is completed; #684's activation-window portion remains open.** A reserved option visible in a payload/workbook is not operational activation reporting. Account age and period-clipped seat-held days do not establish first-observed seat tenure or reassignment semantics.

**When a change applies.** On the **next** report or export requested on **any** web server, without a restart. Effective settings participate in analysis-cache identity. A report already open keeps the settings it was calculated with until refreshed. **Reset to defaults** restores all 33 fields, not just the original six.

**How readers can tell.** While any value differs from its default, every tab of the report shows a banner with the values in use and the defaults; the **How this is calculated** tab always says which settings it documents; and the Excel export's *Settings* sheet notes each customised value with its default. The report never names who made the change.

**History.** The page lists the last 50 changes: when, who (the administrator's sign-in name), and each field's old/new values. Conditional saves reject stale versions with `settingsChanged`; an older client must not silently erase newer customised rules. History is administrative personal data: do not put it in public screenshots or issues.

**Where they are stored.** In `AnalyticsState`, partition **`CopilotAdoptionSettings`**, row **`Current`** (the `Storage` connection string). There is no database change. Without a Storage connection string the editor shows defaults read-only and refuses to save. Prefer **Reset to defaults** to deleting `Current`: deleting that row also loses the change history.

**Storage failures and timed-out saves.** A ten-second storage deadline covers opening the Table, reading settings and conditionally saving/resetting them. If configured storage is unreadable or times out, the report **refuses** with *"The Copilot Adoption score settings couldn't be read, so this report isn't available right now."* (HTTP 503, code `copilotAdoptionSettingsUnavailable`), even if a previous analysis is cached; it never quietly substitutes defaults. Fix Table connectivity/permissions and refresh. After a save times out, **reload the current settings and history before trying again**: the write may have completed without an acknowledgement reaching you. Do not retry an old version blindly. Cancelling your wait does not stop shared analysis another reader is using.

**Anonymous usage statistics are not affected.** If enabled, weekly anonymised adoption figures use default rules for comparability; they can differ from a customised tenant report. Neither opting in to telemetry nor saving a rule grants prompt-processing consent.

---

[Return to Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) · [All topics in this guide](Copilot%20Adoption%20User%20Guide#guide-topics)

[Previous: Copilot Adoption Reviews and Exports](Copilot%20Adoption%20Reviews%20and%20Exports) · [Next: Copilot Adoption Interpretation](Copilot%20Adoption%20Interpretation)
