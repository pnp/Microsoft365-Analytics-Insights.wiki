[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Time Saved Reference**

### 3.6 Time already saved by seat holders (modelled)

Available in the current stable release. This is the model about **people who already hold a licence**, following §2.11: hours only, a range, never measured productivity and never added to the licence or Cowork estimate.

It counts the Copilot actions that seat holders took in the period, from the Copilot audit log, and multiplies each by a visible time credit:

```
monthly actions = actions in the period x 28 / days in the period        (for each kind of action)
high (hours a month) = (Outlook x 6 + Word/PowerPoint/Excel x 6 + Teams meetings x 30 + other x 0) / 60
low  (hours a month) = high x 50%
```

| Kind of action | What counts | Default credit | Basis |
|---|---|---|---|
| Outlook | Actions whose app host is exactly Outlook | 6 minutes per action | Microsoft's Copilot assisted-hours credit for email actions ([Viva Insights metrics](https://learn.microsoft.com/en-us/viva/insights/advanced/reference/metrics)) |
| Word, PowerPoint and Excel | Actions whose app host is exactly Word, PowerPoint or Excel | 6 minutes per action | Microsoft's assisted-hours credit for document actions ([Copilot Dashboard](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard#details-on-the-copilot-assisted-hours-metric)) |
| Teams meetings | Each distinct meeting a seat holder used Copilot in, **once per person**, however many prompts | 30 minutes per meeting | Microsoft credits meeting summaries by the meeting's length. The import doesn't reliably carry that, so this is a fixed, visible fallback |
| Copilot Chat and other surfaces | Everything else | 0 minutes | Microsoft has published no per-prompt credit. They are counted and shown as uncredited actions, so the omission is visible |

**Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)): meetings are counted as distinct meeting rows, and builds before 1856 could store one Teams meeting several times. A seat holder whose interactions in one meeting were linked to different copies was credited for that meeting once per copy. Migration `202610221500003_UniqueOnlineMeetingIds` merges the copies, so after upgrading to 1856 the Teams-meetings figure, and the hours it adds, can fall. That's a correction, not lost data: no interaction is deleted, and each one stays linked to its meeting. See [Upgrade to Stable 1856 → Migration 003](Upgrade%20to%20the%20Next%20Release#migration-003-duplicate-teams-meeting-rows-are-removed).

Rules worth preserving:

- **Meetings take precedence.** An action linked to a meeting is credited only as that meeting, never also as an Outlook, Office or uncredited action.
- **Agents and Cowork are left out entirely.** Cowork has its own estimate.
- **Seat holders scored only from Microsoft's Copilot usage report are left out.** That report has prompt counts but no per-action detail, so they are counted separately as **Excluded users**.
- **Aggregate only.** The estimate is given for the tenant, by engagement band and by department, never per person. Departments with fewer than `MinSeatsPerSegment` (5) seat holders are omitted, and at most `TopSegments` (10) departments are listed, those with the most hours first.
- **The credits are options**, `CopilotSeatOutlookMinutesPerAction`, `CopilotSeatOfficeMinutesPerAction`, `CopilotSeatMeetingMinutesPerAction` and `CopilotSeatUncreditedMinutesPerAction`, returned with the results like every other option (§2.7). The low end uses the shared conservative share (§2.11).
- **Withheld, never guessed.** With no Copilot audit data for the period, the estimate is not assessed. If its query fails or times out, the estimate is not assessed and the analysis is marked incomplete (`FiguresIncomplete`), naming the dataset *seat-holder Copilot time-saved inputs* in the page's incomplete-figures banner. Either way there is no card, no section and no workbook sheet: an empty estimate is never shown as zero hours. A query that succeeds and finds no credited actions is a real zero, and shows 0 hours.

**Where it appears.** A headline card, *Time already saved by seat holders*. For holders of See PII it links to **Review on Licensed users**; for other readers it has no link, because that tab needs See PII. There, the *Seat holders' time saved (modelled)* section shows the range, how many people it covers, the excluded users, the observed actions a month with the credit applied to each, and the department table. Like the rest of that tab, the section needs See PII. The server picks the departments with the default credits, but each department's hours are recomputed from the reader's credits, as the headline and the workbook are. The workbook's *Seat holders time saved* sheet carries the same figures plus the band breakdown, and is included in every workbook, because it is aggregate.

**Reader overrides.** A reader can change any of the four credits for their own browser tab (§2.11). The Excel export then sends only the changed credits as `copilotSeatOutlookMinutesPerAction`, `copilotSeatOfficeMinutesPerAction`, `copilotSeatMeetingMinutesPerAction` and `copilotSeatUncreditedMinutesPerAction`. These are page options, not configuration. The portal and the server both limit them: Outlook to 0–60 minutes, Word/PowerPoint/Excel and meetings to 0–120, and other surfaces to 0–240.

**Cost.** One more query in each analysis, named `SeatHolderTimeSaved` both as a step and as a query in the telemetry (§9). On a synthetic 200,000-user tenant, with 60,000 seat holders and 12 million Copilot interactions, it took about 8 s for a 28-day period and about 43 s for 180 days. That is inside the 90-second per-query limit, but it lengthens the first, uncached load of a long period on a large tenant.

**Past date ranges.** For a past range (§3.7) it counts the actions taken in that range by that range's seat holders, the same population as every other seat figure.

### The licence and Cowork estimates: defaults

The other two modelled estimates have their own visible assumptions. Both are ranges in hours a month: the high end applies each assumption in full, and the low end applies the conservative share, **50%** by default (`CoworkEstimateLowerBoundRatio`, shared by both). A reader can change any of them for their own browser tab, on the **Time saved** sub-tab of **Licence opportunities** and on the **Cowork** tab; they are page options, not tenant settings. The three estimates are never added together.

**Licence estimate:** the time Microsoft 365 Copilot might give back to people who don't hold a licence (the people recommended for one, or all candidates), from their monthly volumes in the Microsoft 365 usage reports:

| Work counted | Default minutes saved per item | Option |
|---|---|---|
| Meetings | 5 | `CopilotMinutesSavedPerMeeting` |
| Emails sent or read | 0.5 | `CopilotMinutesSavedPerMailThread` |
| Files viewed or edited | 1 | `CopilotMinutesSavedPerDocument` |

Each default is Microsoft's published Copilot assisted-hours credit spread over every item observed, because the usage reports count every meeting, email and file, not only the ones Copilot helped with.

**Cowork estimate:** the time Cowork might save **on top of** Microsoft 365 Copilot, by taking on a share of each person's work:

| Work Cowork takes on | Default share | Default minutes saved per item |
|---|---|---|
| Organising the meetings they organise | 25% | 6 |
| Preparing them for the meetings they attend | 10% | 6 |
| Sending the emails they send | 5% | 6 |
| Posting their Teams messages | 1% | 6 |
| Creating documents, out of the files they work on | 2% | 6 |

No study has yet measured Cowork's time savings or how much work people hand to it, so the page labels all of these as assumptions.

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Scoring Reference](Copilot%20Adoption%20Scoring%20Reference) · [Next: Copilot Adoption Period Reference](Copilot%20Adoption%20Period%20Reference)
