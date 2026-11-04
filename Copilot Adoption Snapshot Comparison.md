[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Snapshot Comparison**

## 5d. Taking a baseline and comparing two exports

The portal does not save a baseline or a previous analysis. It does keep imported history, so a retained past range can be analysed again; that is not a saved point-in-time result. Keep an exported workbook as the baseline.

**Available in 1852:** recursive **Snapshot facts** and [`Compare-CopilotAdoptionWorkbooks.ps1`](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/scripts/CopilotAdoption/Compare-CopilotAdoptionWorkbooks.ps1) support a mechanical comparison after checking comparability. Use the script and exports from the matching released build, not later `dev` changes. The script isn't in the release zips: download it from the repository at the tag of your installed build, for example [`1857`](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/1857/scripts/CopilotAdoption/Compare-CopilotAdoptionWorkbooks.ps1).

### The procedure

1. **Use a 28-day period.** Choose **28 days** on the Copilot Adoption page, and use the same length for every export you will compare. It matches Microsoft's own D28 usage reports, and many figures are totals over the period, so files with different period lengths can't be compared.
2. **Export at the start.** Select **Excel report** before the programme starts, and keep the file. That file *is* the baseline: nothing in the product remembers it.
3. **Export again later**, for example after 90 days, for the same population (the same email domain and people filters, or none) and without changing any setting in between.
4. **Run the script on the two files.** It runs in Windows PowerShell 5.1 or PowerShell 7 and needs no modules and no Excel:

   ```powershell
   .\Compare-CopilotAdoptionWorkbooks.ps1 -Before .\copilot-adoption-28d-2026-01-05.xlsx -After .\copilot-adoption-28d-2026-04-05.xlsx
   ```

   For a board pack, write a CSV instead. It is UTF-8 with a byte-order mark, so Excel opens non-Latin text correctly:

   ```powershell
   .\Compare-CopilotAdoptionWorkbooks.ps1 -Before .\copilot-adoption-28d-2026-01-05.xlsx -After .\copilot-adoption-28d-2026-04-05.xlsx -Format Csv -OutFile .\copilot-adoption-change.csv
   ```

   Windows blocks a script downloaded from the internet under the `RemoteSigned` execution policy. Read it, then run `Unblock-File .\Compare-CopilotAdoptionWorkbooks.ps1`.
5. **Don't run `Clean Old Data Data.sql` if you want history for a year-long comparison.** The script is run by hand and keeps only one month of several sources: it deletes older Microsoft 365 usage reports and Microsoft's Copilot usage reports, which this tool reads, and the optional AI interaction history, which it doesn't. It keeps the Copilot audit interactions, so the audit-based figures for an earlier period can still be recalculated. The licence-opportunity, Cowork-readiness and Microsoft-report figures for that period can't. You need to re-export an earlier period exactly when the product has been upgraded between your two exports (see below), so your exported files become the only complete record.

Sample output, from synthetic data:

```text
Copilot Adoption workbook comparison
====================================
Before: C:\Baselines\copilot-adoption-28d-2026-01-05.xlsx
        generated 2026-01-05, period 2025-12-09 to 2026-01-05 (28 days), build <same-release-build>
After:  C:\Baselines\copilot-adoption-28d-2026-04-05.xlsx
        generated 2026-04-05, period 2026-03-09 to 2026-04-05 (28 days), build <same-release-build>

Comparability
  OK        Product build             <same-release-build>
  OK        Settings                  79 options identical (fromUtc, toUtc and toExclusiveUtc place the period in time and are not compared)
  OK        Reporting period length   28 days
  OK        Population scope          Whole tenant

Snapshot facts: 8 changed, 0 added in a later build, 0 removed in the later build, 1 blank in one file, 218 unchanged.
A blank value is unknown, never zero, so no change is calculated for it.

Key                     Before                  After                   Change          Note
---                     ------                  -----                   ------          ----
activeUsers             1200                    1275                    +75
adoptionRatePct         48                      51                      +3
agents.activeAgents     12                      18                      +6
agents.agentUsers       340                     410                     +70
coworkAdoptionPct       12.5                                                            blank in the later file - unknown now, so no change is calculated
fromUtc                 2025-12-09              2026-03-09              +90 days
generatedUtc            2026-01-05              2026-04-05              +90 days
toUtc                   2026-01-05              2026-04-05              +90 days
unlicensed.activeUsers  900                     820                     -80
```

Read a rate together with its count. `adoptionRatePct` rising while `activeUsers` stays flat means the number of licences fell, not that more people used Copilot.

### What the script checks before it compares

| Check | Where it reads it | Why it must match |
|---|---|---|
| **Product build** | *Report* sheet, "Product build" | A figure moves when adoption moves, *or* when the product changes how it counts it |
| **Every setting** | *Settings* sheet: every key except `fromUtc`, `toUtc` and `toExclusiveUtc`, which place the period in time | A threshold that moved changes the figures without adoption changing |
| **Reporting period length** | *Report* sheet, "Period covered" | Many figures are totals over the period |
| **Population scope** | *Report* sheet: the title, the banner lines above the table and "Population". These show an email-domain narrowing, the reader's people filter, an administrator's filter, and attributes a filter names that no longer exist | A narrowed file compared with a wider one reads as a collapse in every headcount |

If any check fails, the script names each failed check, shows both values, and exits with code **1** without comparing anything. If the product was upgraded between your two exports, the fair fix is to export the earlier period again under the current build: choose an explicit date range on the Copilot Adoption page. `-Force` compares anyway and prints the failed checks at the top of the report and on the error stream. Some of the change it shows may then come from the product rather than from adoption.

It also prints **cautions** that don't stop the comparison: one file exported with the See PII permission and the other without it (the row counts of lists that name people differ for that reason alone), a file whose figures are incomplete because a query failed, and two files given the wrong way round.

### What the script reports

Every *Snapshot facts* key whose value changed, with the value before, the value after and the change: a difference for numbers, and a number of days for dates. `-IncludeUnchanged` lists every key. A note marks a key that is:

- **added in a later build**: only the later file has it, so the earlier export has no value for it. This is a product change, not a failure;
- **removed in the later build**: only the earlier file has it;
- **blank in one file**: the figure was unknown when that file was produced. A blank is never read as zero, so no change is calculated.

The script reads only the *Report* sheet's header, *Snapshot facts* and *Settings*. It never reads *Run diagnostics*, whose keys depend on which steps of the run reported. Exit codes: **0** the comparison was produced, **1** the files aren't comparable, **2** a file couldn't be read or isn't a Copilot Adoption workbook. `Get-Help .\Compare-CopilotAdoptionWorkbooks.ps1 -Full` describes every parameter.

### Snapshot facts keys

*Snapshot facts* carries every scalar figure of the analysis as one `key | value` row, sorted ordinally by key. The keys are the API's serialised property names, generated by reflection over `CopilotAdoptionSummary`, so a figure added to the analysis reaches the sheet without anyone listing it.

- **A figure inside a section is keyed by the section and the figure, joined by a dot**, at any depth: `agents.activeAgents`, `seatHolderTimeSavedEstimate.credits.outlookMinutesPerAction`. Before [#640](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/640) nested sections were skipped, so no agent figure could be compared between two exports.
- **A list is written as its row count**, for example `warnings.count` or `agents.usageByAgent.count`. Its rows are on their own sheets.
- **A breakdown with a fixed set of values has a row per value, keyed by the value's stable name**: `bandBreakdown.NeverUsed` to `bandBreakdown.Champion`, `agents.healthBreakdown.Retire` to `agents.healthBreakdown.Keep`, and `coworkValueEstimate.activities.sendEmail`. A key is never a display label, and never tenant data such as a department or agent name.
- **The keys come from the product, not the data.** A section that wasn't measured still writes all of its keys, blank, so two exports line up row for row.
- **A key added in a later build has no value in an earlier export.** That is a change in the product, not in adoption.
- `options`, `diagnostics` and `leadershipComparison` are deliberately excluded. Options are on *Settings*, timings on *Run diagnostics*, and the independently refreshed leadership comparison has its own *Leadership comparison* sheet. The comparison script does not compare that sheet.

| Key family | What it holds |
|---|---|
| *(no prefix)* | The headline figures, Cowork use and readiness, the reclaim tiers, and the period itself (`generatedUtc`, `fromUtc`, `toUtc`, `windowDays`) |
| `agents.` | The agent estate: `activeAgents`, `knownAgents`, `customAgents`, `agentUsers`, `licensedAgentUsers`, `agentInteractions`, `interactionsPerAgentUser`, `historyDays`, `mostPopularAgent`, `mostVersatileAgent`, a row per health verdict, and the row counts of its lists. These are the baselines for the 2026 Work Trend Index's agent measures |
| `bandBreakdown.` | Licensed users in each engagement band |
| `dataSources.` | Which imports supplied data, the dates and period of Microsoft's usage reports, and whether the tenant conceals user information |
| `unlicensed.` | Unlicensed Copilot Chat: `activeUsers`, `interactions`, `interactionsPerUserPerMonth`, `agentUsers`, `truncated` |
| `coworkCreditPosition.` | **Copilot Studio capacity snapshot**, not Cowork usage or credits available to Cowork. The legacy key family remains unchanged: `available`, `entitled`, `consumed`, `available_credits`, `payAsYouGoConsumed`, `status`, `snapshotUtc` |
| `coworkValueEstimate.`, `coworkFullRolloutEstimate.`, `coworkWithoutLicenceEstimate.` | The modelled Cowork estimates: `cohortUsers`, `projectedCoworkTasks`, `hoursPerMonthLow`, `hoursPerMonthHigh`, and the observed work they rest on, a row per kind of work under `activities.` |
| `licenceOpportunityEstimate.`, `licenceChatUsersEstimate.`, `licenceAllCandidatesEstimate.` | The modelled licence estimates and their observed inputs: `addressableMeetings`, `addressableMailThreads`, `addressableDocuments`, `hoursPerMonthLow`, `hoursPerMonthHigh`, `candidatesCapped` |
| `seatHolderTimeSavedEstimate.` | Modelled hours for seat holders, their observed inputs (`observedOutlookActions` and the other `observed*` counts), and under `credits.` the minutes credited per action |
| `userFilter.`, `globalFilter.` | The people filters applied: `matchedPeople`, `directoryPeople`, and the row counts of their conditions |

A change in an observed input is real even when the hours built on it are modelled, and the modelled hours are only comparable when the *Settings* sheets match.

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Capability Comparison](Copilot%20Adoption%20Capability%20Comparison) · [Next: Copilot Adoption Review and Limitations](Copilot%20Adoption%20Review%20and%20Limitations)
