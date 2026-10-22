[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Period Reference**

### 3.7 The reporting period: rolling windows and past date ranges

Available in the current stable release. Practical steps and exact warning texts are in the [user guide](Copilot%20Adoption%20User%20Guide#choosing-the-reporting-period).

There are two kinds of period:

| | Rolling window | Explicit (past) date range |
|---|---|---|
| **Request** | `windowDays` = 7, 28, 90 or 180. Any other value snaps to the nearest | `from` and `to`, both `yyyy-MM-dd`. When present they replace `windowDays` |
| **Dates** | The last *N* calendar dates, ending now (§3.1) | `from` to `to` inclusive, in UTC: 7 to 180 dates, ending no later than yesterday, starting no earlier than 1753-01-01 |
| **Seat holders** | Today's (`user_license_type_lookups`), as before this release | From licence history: everyone holding a Copilot-seat licence type at any point in the range |
| **Named lists** | Shown to holders of See PII | Never shown |

Every endpoint except `availability` accepts `from` and `to`: `summary`, `licence-types`, `sql`, `filters`, `licensed-users`, `opportunities` and `cowork` with their `/export`s, and `export/workbook`. Each period is analysed and cached on its own. A request that breaks a rule is refused with `400`, and the error's `code` (repeated as its `message`) is the translation key the portal shows:

| Code | Refused because |
|---|---|
| `copilotAdoption.error.missingDate` | Only one of `from` and `to` was sent |
| `copilotAdoption.error.invalidDateFormat` | A date is not `yyyy-MM-dd` |
| `copilotAdoption.error.invalidDateRange` | Fewer than 7 or more than 180 dates, or the range ends today or later |
| `copilotAdoption.error.dateTooEarly` | The range starts before 1753-01-01 |

The portal's controls produce both kinds: the **Period** list is rolling; **Last calendar month**, **Last calendar quarter**, the four settled presets and **Custom range** are explicit. A custom range is checked in the browser by the same rules before it is sent.

**One seat population per range.** A past range resolves licence-history availability once, as the first completed licence refresh (`MIN(completed_utc)` of `dbo.license_refresh_runs`), then uses one definition of "seat holder" in every seat-dependent query: licensed users, usage by app, the unlicensed figures (unlicensed means not in that population), licence opportunities, Cowork readiness and credits, and time saved by seat holders (§3.6). Mixing today's holders in one query with history in another would count the same person as licensed in one chart and unlicensed in the next.

- **Overlap.** A history row counts when it overlaps `[from, to + 1 day)`.
- **Held days** are clipped to the range and merged per person across overlapping or consecutive seat licence types, so two SKUs held at once count once. They cap the days a person's expected activity is worked out from: someone who held a seat for 10 days of a 90-day range is expected to be active over those 10 days, not 90.
- **Seeded rows** (`from_source = 0`, written at the first refresh) are treated as held from the range start. A range that starts before history began therefore includes everyone who held a seat at the first refresh, which errs in both directions. Warning `licenceHistoryPartialForRange` carries the history start date.
- **No history.** If the licence-history tables are missing or no refresh has completed yet, the range falls back to today's seat holders, with warning `licenceHistoryUnavailableForRange`.

**Everything else is as of today.** Department, manager, country, office, company, account status and reclaim exclusions are today's values (warning `currentOrgDataForPastRange`). The agent inventory is computed for the same number of days ending now, not for the range (warning `agentInventoryAsOfNow`). Microsoft 365 usage-report evidence for opportunities and Cowork readiness is read for the range's dates only.

**Reclaim acts only on seats that exist today.** A past seat holder who no longer holds a seat gets no reclaim tier; their reason reads *"No reclaim action - this person no longer holds a Copilot licence."* Disabled-account reclaims count only people who still hold a seat. Idle (never used or dormant) former holders are counted in `reclaimSeatsNoLongerHeld`, a fourth reconciliation term: *never used + dormant + disabled-but-active = reclaimable + held back for window mismatch + held back for review or exclusion + no longer hold a seat*.

**A past range never names people.** Its people are described with today's departments, managers and account status, and reclaim and recommendations can only be acted on today, so:

- `licensed-users`, `opportunities` and `cowork`, and their CSV exports, answer `400` with code `copilotAdoption.error.pastRangeNamedListsHidden`, even for See PII;
- the summary drops the manager roll-up, as it does for a reader without See PII;
- the workbook leaves out its per-person sheets, and its cover says *"not included (historical range)"*;
- the portal hides only the person lists (the Licensed users list, Licence opportunities' **Candidates** and Cowork's **People to enable**) and keeps every aggregate section of those tabs. In a list's place, a See PII holder sees the past-range note and a reader without See PII the usual See PII note. Every past range carries warning `pastRangeNamedListsHidden`.

Counts stay.

**Exports.** The workbook is named `copilot-adoption-<from>-to-<to>…-<generated>.xlsx` rather than `copilot-adoption-<N>d…-<generated>.xlsx`, and its method sheet gains a *Reporting period* row stating the UTC dates. A printed page's header labels the period *Custom range* and gives its dates.

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Time Saved Reference](Copilot%20Adoption%20Time%20Saved%20Reference) · [Next: Copilot Adoption Manager Reference](Copilot%20Adoption%20Manager%20Reference)
