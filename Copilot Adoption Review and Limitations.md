[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Review and Limitations**

## 6. Feature review checklist

Run through this for **every** change to the Copilot Adoption area.

**Purpose**
- [ ] Does this change help answer "who is wasting a licence" or "who needs a licence"? If not, does it belong in the Copilot reports (**Insights → Copilot → Usage** or **Prompt insights**) instead?
- [ ] Does it change a decision, or is it interesting-but-inert?

**Explainability**
- [ ] Does every new figure carry an "i" tip with *what*, *how*, the *formula*, and the *source*?
- [ ] Does the tip quote the **actual options returned by the API** rather than hard-coded numbers?
- [ ] Is any new threshold, weight or normalisation added to `CopilotAdoptionOptions` — with a `[JsonProperty]` camelCase name — and to the methodology tab and this page?
- [ ] Is any explanation that is identical across rows stated **once** rather than per row?

**Honesty**
- [ ] Are percentages shown with their absolute counts?
- [ ] Does the figure degrade to an explicit warning (not a silent zero) when its import is missing?
- [ ] Is a metric hidden entirely rather than shown as "0%" when the feature is not in use on the tenant?
- [ ] Does a normalised figure keep the same meaning across all period options (7 / 28 / 90 / 180 days, and an explicit date range)?
- [ ] Does a new seat-dependent figure use the period's one seat population (today's holders for a rolling window, licence history for a past range), rather than querying licence assignments itself? (§3.7.)
- [ ] Is a modelled figure in hours only, shown as a range with its assumptions, and never added to another estimate? (Principle 2.11.)

**Consistency**
- [ ] Is the scoring logic in `CopilotAdoptionScoring` (one implementation, unit-tested), not duplicated in SQL or TypeScript?
- [ ] Do the CSV export, the on-screen list and the summary all come from the same cached analysis?
- [ ] Do band and action colours match the shared palettes, so two views never appear to disagree?
- [ ] Does an aggregate average the **same population** its other dimensions describe? (The frequency/intensity bubble colours by the *active* users' mean, because both its axes are active-only; the department table uses the whole-population mean, because it is reporting on all the licences.)
- [ ] Does a chart's centre total, or a "these counts sum to…" claim, actually equal the sum of what is drawn? Aggregates built from the scored rows are capped by `MaxLicensedUsersScored` and are not necessarily the licence count.

**Charts**
- [ ] Does a bubble/area encoding scale by **area**, with no constant added to the radius? Adding a fixed minimum radius silently inflates the smallest categories.
- [ ] Is there axis headroom so the largest marker and its label are not clipped by the SVG viewBox?
- [ ] Does a treemap lay its rows along the **shorter** side of the remaining space? Using the longer side still fills the area exactly but produces unreadable slivers.
- [ ] Is the chart type chosen for the question, not for novelty? Doughnuts and stacked areas are for composition; bars and lines are for comparison; a radar is for *shape*. A radar with many axes, or with axes on different units, looks impressive and says nothing.
- [ ] Does the chart survive greyscale and colour-blindness — is every meaning carried by something other than hue as well? (Principle 2.8.)
- [ ] If a visual is added to the page, is it also added to the Excel export — and vice versa? The two are meant to carry the same report.

**Navigation and empty states**
- [ ] Does every aggregate that names a population drill through to exactly that population, filtered on the **same key it was grouped by**? (Principle 2.9.)
- [ ] Is the resulting filter visible and reversible, rather than a hidden state the reader cannot see or clear?
- [ ] Does this screen have a designed empty state that says *why* it is empty and what to do next? (Principle 2.10.)
- [ ] Are two different measures ever given the same name? "Habit rate" (weighted score) and "how often people open Copilot" (raw days) were one word apart from being indistinguishable.
- [ ] Does each action/label name the **step to take** rather than the state the reader is in, and is it distinct from every other label? Pinned by `EveryActionLabel_IsDistinctAndNamesTheStepToTake`.

**Excel export**
- [ ] Does any new figure appear on the correct sheet, with its explanation?
- [ ] Do the workbook tests still pass? They generate a real file and validate the package, and they are the only thing standing between a malformed part and a customer seeing "Excel found unreadable content".
- [ ] Are new thresholds added to the **Report** sheet? A snapshot that does not record the rules it was scored by cannot honestly be compared with another one.

**Scale** — assume a tenant of ~200,000 users
- [ ] Any new query batched rather than per-user, and SARGable (no `LOWER()` on an indexed column)?
- [ ] Any new aggregation done in the existing in-memory pass rather than as another database round trip?
- [ ] If a new index is proposed, is there a measured before/after benchmark? (See the engineering notes on proving schema changes.)

**Documentation**
- [ ] Is this page updated in the same pull request?
- [ ] Do new user-visible behaviours get a plain-English release-note line?

---

## 7. Known gaps and possible next steps

**Release scope, not issue-title scope.** The behavioural **Transformation Paradox** view (#649) is **deferred**, not shipped: it needs a distinct-insight decision before a prototype. Optional [prompt taxonomy](Prompt%20Categories) does not implement #652's O*NET-specific mapping or establish model accuracy. **1854 ships 33 governed settings; #683 is completed.** #684's operational activation window remains open, not an available control. [Settings scope](Copilot%20Adoption%20Settings) distinguishes editable targets from fixed windows/caps.

Assessed against Microsoft's own 2026 tooling (the M365 admin-centre Copilot dashboard, the Copilot Control System measurement pillar, Viva Insights' Business Impact Report, and Microsoft's free [Analytics Hub](https://microsoft.github.io/Analytics-Hub/) template library) and the commercial tools in this space.

**The strategic shift to be aware of:** "who is using Copilot" is now largely a solved, free, native capability. The frontier has moved to three things — **credit/consumption cost management, defensible business value, and readiness grounded in real data exposure**. Microsoft ships free Power BI templates for all three (ValueLens, Consumption Central, Cowork Credit Chargeback), and competitors compete on idle-licence reclamation *in currency*, oversharing readiness, and cross-vendor "shadow AI" spend.

**The good news:** most of the raw signal is already imported and simply not surfaced.

**Status of the older ideas below.** This is an ideas archive, not a promise that every item ships in this release. Model/plugin mix and labelled-resource share are surfaced in 1852's [DLP governance section](Copilot%20DLP%20and%20Governance#copilot-governance-signals). Actual attributed credits have their own [Agent costs](Agent%20Costs) view; automatic reconciliation with audit estimates is not established. **Ideas 1–3 are largely delivered, since Stable 1857, on separate pages:** [Copilot spend](Copilot%20Spend) shows who consumed Copilot credits, by person and by organisation group, and [Copilot investment](Copilot%20Investment) models the licence cost per active holder and the licence cost freed by reclaiming idle seats, from administrator-saved assumptions. Putting currency on the Copilot Adoption page itself would still change its **hours-only** contract and needs a separate product decision.

### Tier 1 — high value, data already captured

| # | Feature | Why it matters | Data |
|---|---|---|---|
| 1 | **Copilot Credits cost analytics and chargeback** | Cowork and agents put Copilot on a metered bill. "What are we spending, on whom" is the budget owner's first question. Roll up to licence/department/manager, add a showback view and a forecast against a prepaid pack | `copilot_chats.copilot_credit_estimate_total` **and** the `_json` breakdown are already stored per interaction |
| 2 | **Cost per *active* user** | Licence price plus credits divided by active or habitual users — what each productive user actually costs once idle licences are amortised | Above + a per-licence cost input |
| 3 | **Reclaimable spend in currency** | Turns the reclaim count into the number a CFO acts on. Four buckets: purchased-but-unassigned, assigned-never-used, dormant, active | Needs Graph `subscribedSkus` for purchased-vs-assigned |
| 4 | **Model mix / deep-reasoning share** | Premium models carry far more credit weight. Flags expensive usage patterns | `copilot_ai_models` already detects deep-reasoning models |
| 5 | **Grounding rate** | Share of interactions grounded in tenant content vs generic chat. Low grounding means a licence is buying what free Copilot Chat already gives — a *downgrade* recommendation the tool cannot currently make | `copilot_event_files`, `copilot_event_accessed_resources` |
| 9 | **Data-exposure signal** | Which interactions actually touched unlabelled or highly-sensitive content. Defensible precisely because it is what Copilot *did* touch, not a hypothetical scan | `CopilotEventAccessedResource.SensitivityLabelId` is already stored |

### Tier 2 — valuable, heavier or needs a new import

- **Actual credit consumption:** available separately through [Agent costs](Agent%20Costs), with delegated consumption in 1852. A billed agent's identifier is not automatically matched to its audit identifier, so this is not an implemented estimate-versus-bill reconciliation.
- **Deterministic hours models:** current seat-holder/licence/Cowork models expose **per-reader assumptions**. Their time-credit coefficients are not additional fields in the 33-control tenant editor. Crediting meetings by reliably imported actual duration remains a separate idea; the fixed fallback is visibly modelled.
- **Before/after adopters vs matched non-adopters** — a possible difference-in-differences view, not a shipped causal analysis. [Licence history](Database%20Schema#licence-history) records observed changes from the first completed post-upgrade refresh, not exact assignment dates before that baseline.
- **Time-to-first-value and time-to-habit by onboarding cohort.**
- **Agent depth:** the usage-based breadth, depth, builders, reach and growth measures shipped in 1852 are described in §3.9 and the Agents section. Do not interpret them as billed credits or a proven billed/audit identity join.
- **Shadow / third-party AI usage** — the "paying twice for AI" signal. Our importer currently handles `CopilotInteraction` only; `ConnectedAIAppInteraction` / `AIAppInteraction` are separate ingestible operations.
- **Survey comparison guidance** — compare approved, aggregated employee-survey results with the adoption workbook outside the product; see [Pairing usage with an employee survey](Copilot%20Adoption%20Reviews%20and%20Exports#pairing-usage-with-an-employee-survey). Survey ingestion and individual-response linkage are not part of this feature.

### Deliberately rejected

- **AI-generated narrative summaries.** Microsoft is adding a natural-language analyst agent. This breaches design principle 2.1 outright: prose that reads authoritatively and cannot be verified. Our template-based per-user justifications are deterministic and traceable, which is the *better* answer, not a lesser one.
- **A named-user fluency leaderboard.** Microsoft's Readiness Report ranks individuals to find "natural champions". Ranking named individuals against each other is a stated non-goal (§1). A department- or cohort-level wave-planning version is fine; a per-person ranking is not.
- **Generic usage reporting.** Prompts, trends and per-app breakdowns for their own sake belong in the Copilot reports (**Insights → Copilot → Usage** and **Prompt insights**). Anything here must be framed around licence spend, cost drivers or value.

### Still open from earlier reviews

- **Pre-aggregated rollups.** *Re-scoped after measurement — see "Measured at scale" below.* The analysis derives everything from repeated joins over the raw Copilot facts. Rollups maintained at import time remain the answer for the widest windows and are the prerequisite for the credit analytics above being affordable, but they are **no longer the first fix**: the dominant cost turned out to be how the aggregate was written, not how much data it read, and that has been fixed without any schema change. This is still the largest piece of engineering on this list and needs migrations plus the before/after benchmarks the schema-change policy requires.
- **Streaming the workbook** rather than buffering it, and a per-worker concurrency limit on export.
- **Caching only compact summary data** and paging detail from a persisted analysis, rather than holding the whole scored object graph per window.

### Measured at scale

Historical engineering benchmark on a synthetic **200,000-user tenant** — 60,000 Copilot licences, 34,000 with activity, **12,000,000 interactions over 365 days** — against `LicensedUsersSql`, with `SET STATISTICS IO/TIME`, medians of three runs discarding the cold run. Never against a customer database. The **365-day row is an engineering test, not a selectable portal period**: the portal supports rolling 7/28/90/180 days and past ranges of 7–180 days.

The finding was not what the earlier audit assumed. The fact scan was cheap; **the cost was asking for three `COUNT(DISTINCT ...)` in one `GROUP BY`**. SQL Server streams a *single* distinct aggregate cheaply, but two or more force it to fan the input out through a spool and process each distinct separately — and that spool was most of the query. It also pushed the query past the 90-second command timeout, so on a large tenant the report **degraded to a warning rather than merely being slow**.

| Window | | Logical reads | of which worktable | Elapsed |
|---|---|---|---|---|
| 28 days (default) | before | 114,750,742 | 25,413,875 | 281 s |
| | **after** | **772,272** | 232 | **73 s** |
| 365 days (widest) | before | 115,172,403 | 25,835,536 | 303 s |
| | **after** | **818,851** | 792 | **135 s** |

Both metrics improve at both selectivities and the spool disappears. Isolation runs confirmed the cause precisely: removing *one* of the three distinct counts changed almost nothing (36.6M reads), removing all three collapsed the query to 92k — and narrowing `app_host` from `nvarchar(MAX)`, the intuitive suspect, was worth about 1%.

Correctness was gated before performance: old and new aggregates were run side by side over the same window and compared row for row — **33,999 rows each, zero differing**. That comparison exists because the real risk is NULL handling: `COUNT(DISTINCT CASE WHEN ... END)` ignores NULLs implicitly, whereas the rewrite must exclude them explicitly.

`LicensedUsersQuery_NeverAsksForSeveralDistinctCountsInOneGrouping` pins the shape, because re-introducing it is an innocent-looking edit whose damage only appears on a tenant nobody tests against.

These query timings are not full API acceptance results or a guarantee for a particular SQL tier. In particular, the 135-second engineering result exceeds the usual 90-second per-query budget; it must not be described as a successful selectable 365-day report. Wider-history rollups and other query-shape work remain separate engineering decisions.

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Snapshot Comparison](Copilot%20Adoption%20Snapshot%20Comparison) · [Next: Copilot Adoption Demo Data](Copilot%20Adoption%20Demo%20Data)
