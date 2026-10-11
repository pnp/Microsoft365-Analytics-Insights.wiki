Use **Microsoft 365 Advanced Analytics** to investigate the questions raised by Microsoft's **2026 Work Trend Index**: is Copilot becoming a habit, are agents spreading into useful workflows, are managers participating, and what should an enablement programme do next?

This page connects those questions to the portal's actual measurements and explains how the solution produces them. It is an operator guide, **not a tenant edition of Microsoft's report, a readiness index, or a productivity score**. You do not need to read the source code to use it.

> **Release status — checked 11 October 2026:** Stable build **1850** already supports the core adoption/licence analysis, historical reporting periods, workbook exports and modelled time-saved estimates. The additions identified below require the **upcoming .NET Framework release after 1850**, which has not been published or merged into code `main`. No new build number is implied. Publishing this wiki page does not install those features.

| Available in 1850 | Upcoming Framework release |
|---|---|
| Core frequency/depth/breadth scoring, adoption bands, licensed/unlicensed analysis, licence opportunities, observed Cowork interactions, the three separate time-saved models and historical-range exports | Configurable score weights/band thresholds; manager modelling; leadership comparison; verified agent Origin/Kind and counted-turn improvements; agent breadth/depth/builders/reach and settled growth; Microsoft's tenant prompt line; optional prompt categories and Agent 365 catalog; recursive Snapshot facts and the comparison script |

For ordinary navigation and screenshots, use the [Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide). For the full metric contracts, use [Copilot Adoption Tool](Copilot%20Adoption%20Tool). This page explains their relationship to the research.

### Contents

- [From Microsoft's research to your tenant](#from-microsofts-research-to-your-tenant)
- [Choose the question before the chart](#choose-the-question-before-the-chart)
- [Prepare the evidence and permissions](#prepare-the-evidence-and-permissions)
- [How the solution works](#how-the-solution-works)
- [Is use becoming a habit?](#is-use-becoming-a-habit)
- [Are agents becoming part of work?](#are-agents-becoming-part-of-work)
- [Are managers and leaders participating?](#are-managers-and-leaders-participating)
- [What work are people asking AI to do?](#what-work-are-people-asking-ai-to-do)
- [What governance signals accompany that use?](#what-governance-signals-accompany-that-use)
- [How does Microsoft's own tenant prompt figure fit?](#how-does-microsofts-own-tenant-prompt-figure-fit)
- [What can we say about time and productivity?](#what-can-we-say-about-time-and-productivity)
- [Make the comparison repeatable](#make-the-comparison-repeatable)
- [When a figure is blank](#when-a-figure-is-blank)
- [Questions the product cannot answer](#questions-the-product-cannot-answer)
- [Sources and implementation evidence](#sources-and-implementation-evidence)

## From Microsoft's research to your tenant

Microsoft's [2026 Work Trend Index Annual Report: Agents, human agency, and the opportunity for every organization](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization), published on 5 May 2026, discusses three connected ideas: AI can expand individual capability; leaders must redesign how work happens; and organisations need shared learning practices, not just individual experimentation.

Those ideas come from **different kinds of evidence**. Keep them separate when discussing your own organisation:

| Research evidence | What its denominator and method mean | What this solution can supply instead |
|---|---|---|
| Microsoft's aggregated, anonymised Microsoft 365 telemetry | Agent-growth telemetry across Microsoft 365 Copilot Agents and SharePoint, March 2025–March 2026. The monthly-active-agent definition includes an agent with at least one day of user-initiated use **or** at least one autonomous run in a rolling 28-day period; other research measures have their own population filters | Imported tenant audit observations, with the narrower origin/coverage rules below. Separate billing evidence cannot complete or be added to that definition |
| The Work Trend Index survey | Self-reported experiences from 20,000 AI-using knowledge workers in ten markets, fielded February–April 2026. People answering “never” or “don't know” about AI use were screened out. Survey findings describe those respondents, not all tenant accounts | Usage and organisational metadata. No imported answers about confidence, training, incentives, human agency or work quality |
| The report's work-activity analysis | Intermediate Work Activities mapped to O*NET Generalized Work Activities, using fractional shares when one conversation contains several activities. The methodology describes a one-week North American commercial sample, excluding education | Optional, single-category prompt classification against a local administrator taxonomy. It is **not** that O*NET analysis |

The report's **15× year-on-year growth in active agents** describes Microsoft's customer base. It is not a growth requirement for one tenant, a benchmark applied by this product, or evidence that an organisation below it is failing.

The report also presents an illustrative four-mode framework: asking, delegation, exploration and collaboration, with human and agent involvement considered independently. It is not a ready-made scoring taxonomy. The solution's optional **Directing/Supervising annotations do not calculate those modes**.

**Decide who your local question is about.** “Knowledge workers using AI” is not interchangeable with every Entra account, every Microsoft 365 licence holder or every Copilot seat holder. Agree an appropriate departmental/pilot scope, document exclusions and keep the actual report denominator visible. Telemetry cannot identify the Work Trend Index's survey population or “Frontier Professionals” for you.

## Choose the question before the chart

Start with a question you can act on. The detailed sections below give each measurement's source, unit, window and limits.

| Local question inspired by the report | Where the operator goes | Action the evidence supports | Do not conclude |
|---|---|---|---|
| Is everyday AI use becoming a repeatable habit? | **Insights → Copilot Adoption → Executive / Analyst view**: adoption funnel, engagement mix, frequency/intensity and enablement plan | Separate onboarding, re-engagement, second-app scenarios and advocate recruitment | A high score proves skill, good judgement or productivity |
| Where is demand outside our paid-seat population? | **Unlicensed usage** and **Licence opportunities** | Review frequent Copilot Chat use alongside collaboration/document workload before reallocating seats | Every unlicensed user needs a paid seat, or the candidate score is measured ROI |
| Are agents spreading, or concentrated in a few teams? | Upcoming **Analyst view** department agent columns and **Agents** reach/growth | Distinguish reach from repeated use; find workflows worth enabling elsewhere | Every agent exists in the usage inventory, or raw audit rows equal turns |
| Are people building reusable workflows? | Upcoming **Agent builders** beside department agent use | Identify departments with create/publish/share activity and discuss enablement support | The counted builder owns a particular usage or billing agent |
| Are managers and leaders modelling use? | Upcoming manager comparison and **Leadership group compared with the tenant** | Compare like-for-like licensed/unlicensed manager groups; discuss support with teams | Manager use caused adoption, or the result measures employees' perceptions of support |
| What kinds of work are people asking AI to do? | Upcoming optional **Reports → Copilot → Prompt categories** | Review the reported sample's goals, taxonomy version and failed/capped classifications | The mix reproduces Microsoft's work-activity percentages or measures actual delegation |
| What safety and grounding evidence accompanies use? | **Insights → DLP impact**, including upcoming governance signals | Review reported flags, label/resource use and policy matches through approved governance processes | A rate is a security-effectiveness rating, or an event proves protected content leaked |
| Did an enablement intervention coincide with change? | **Excel report**, matched settings/periods/scopes and an approved external survey | Keep a baseline, compare comparable facts, and investigate changed usage and experience together | A before/after increase proves causality, profit or better work |

## Prepare the evidence and permissions

Check **Administration → Service configuration / Service health** before interpreting empty or low figures. That check needs **Administration**; ordinary aggregate report reading does not.

### Which feeds enable which answers

These are independent imports. Enabling one does not supply the others.

| Feed or setting | Enables | Required access and operational checks |
|---|---|---|
| **User metadata**: Graph directory, organisational SKUs and licence assignments | Seat classification and denominators; department/manager attributes; licence history after completed refreshes | Runtime Graph application grants including `User.Read.All`, `Organization.Read.All` and the documented group grants for import scoping. Confirm the user/licence refresh succeeded |
| **Copilot interactions**: `Copilot` import from the Office 365 Management Activity API | Audit-sourced engagement, unlicensed Chat use, app/agent usage, Cowork interactions, resource/embedded-DLP evidence and growth history | Admin-consented `ActivityFeed.Read`, tenant auditing and sufficient retained history. The live feed normally arrives about 2–3 days late |
| **Power Platform activity**: `ImportPowerPlatform`, including Copilot Studio authoring | Upcoming builder counts | `ActivityFeed.Read` plus auditing enabled in the relevant Power Platform environments. Creation/publishing/sharing is not the Copilot interaction feed |
| **Microsoft Copilot usage reports**: `GraphCopilotUsageReports` | Licensed-user fallback evidence and the upcoming official tenant prompt line | Admin-consented Graph application `Reports.Read.All`; global Microsoft cloud. Confirm report date, version and concealment status |
| **Microsoft 365 usage reports**: Teams, Outlook, SharePoint and OneDrive | Licence opportunity and Cowork workload/readiness forecasts | `Reports.Read.All`, workload reports enabled and their dated snapshots available. These are report-derived workloads, not Copilot task counts |
| Optional **Copilot AI interaction history** plus separate **Prompt categories** opt-in | Prompt statistics and, in the upcoming release, sampled goal-category facts | Explicit application `AiEnterpriseInteraction.Read.All` consent, the user's `M365_COPILOT_BUSINESS_CHAT` service plan, pilot/user rotation and cap; a compatible model and durable administrator opt-in for categories |
| Optional **Copilot Studio credits** | Capacity snapshot and separate upcoming billed-agent consumption evidence | Capacity: Power Platform Reader for the runtime enterprise application. Upcoming consumption: delegated billing permissions and a connected authorised administrator, with durable credential storage |
| Optional **Agent 365 package catalog** | Upcoming catalog of packages that exist and usage metrics Microsoft supplies | Tenant Agent 365 licence, application `CopilotPackages.Read.All` with consent, global cloud, explicit off-default import toggle |
| Optional **DLP.All**: `ImportDlp` | The separate tenant-wide DLP view for other workloads | Explicit `ActivityFeed.ReadDlp` consent. **Not needed for Copilot-embedded DLP or its governance signals; never combine the feeds** |

Use [Prerequisites](Prerequisites), [Configuration Reference](Configuration%20Reference#what-to-import--importjobsettings), [App Registrations Setup](App%20Registrations%20Setup), [Agent Costs Setup](Agent%20Costs%20Setup) and [Prompt Categories](Prompt%20Categories) for setup. This page does not replace their consent or networking instructions.

### Reading access is not administrative access

- **Aggregates:** available to signed-in readers, subject to server-enforced report scope, source availability and privacy suppression. The Agent 365 catalog is an **Administration** report.
- **Administration** (`Portal.Administration`): configuration, health, score settings, leadership-group setup, prompt opt-in and billing connection. Installing the solution or holding this role does **not** grant See PII.
- **See PII** (`Portal.SeePII`): authorised named-user lists, applicable rankings, people filters and person-level exports. Past ranges hide named action lists even from these readers.
- **Global report-filter bypass in the upcoming release requires both roles.** Neither role overrides small-group suppression.

See [Portal Permissions](Portal%20Permissions) and [Report Filter](Report%20Filter). Keep portal-role enforcement enabled; do not use an enforcement bypass to make a small cohort reportable.

### Upgrade before enabling upcoming feeds

The upcoming release still runs on **Windows / .NET Framework 4.8**. Its saved installer configuration is **3.2.0**; old files load with the new optional services off. It does not introduce Redis.

After `202610021200001_LicenceHistory`, apply these **three purely additive migrations in order**:

1. `202610071200001_Agent365PackageCatalog`
2. `202610071400001_CopilotTurnPairing`
3. `202610080900001_AddPromptCategories`

They add empty tables/own indexes and a nullable conversation-id column, not a rewrite/backfill of existing facts. Brief schema locks can still wait on active work. Use matching release binaries and migrations, pause importers during the maintenance window, and follow [Updating the solution → Exact migration and manual-script order](Updating%20the%20solution#exact-migration-and-manual-script-order). The future release's matching manual assets must be published before treating them as release downloads.

**A model provisioned by the installer is not prompt-processing consent.** Agent 365 import, model provisioning and the durable category opt-in are separate decisions.

## How the solution works

The portal is not querying Microsoft services afresh every time someone opens an adoption chart. It reads evidence already imported into the solution.

1. **Collect independent sources.** The activity importer reads Management Activity audit records and the enabled Graph directory/licence/usage-report feeds. Optional history, package and billing imports have their own permissions, cadence and checkpoints. The installer and runtime use separate Entra app registrations; runtime Azure access is RBAC-first, with the documented resource grants.
2. **Persist facts, not a ready-made WTI answer.** Azure SQL holds Copilot interactions and their resource/message/model/plugin metadata, directory/licence/report facts, authoring events and optional category/catalog/billing facts. Audit metadata is not prompt text. Interaction-history statistics and category enrichment are separate from audit records.
3. **Keep operational state separate.** The `AnalyticsState` Azure Table holds configuration, import/delta checkpoints and optional opt-ins, taxonomy versions, leadership membership/request state and protected delegated credentials. Some per-user interaction-history watermarks are SQL facts. No Redis is required.
4. **Analyse a defined period and population.** Server-side SQL aggregates the retained facts; the analysis applies the shared score and cohort rules. The web app shares an in-flight analysis and caches completed analyses in-process for about ten minutes, keyed by period, seat classification and effective customised score settings. A narrowed view is derived from that analysis with server-enforced scope; explicitly tenant-wide sections remain labelled.
5. **Return the working with the answer.** The typed API sends facts, source/coverage warnings and options to the multilingual SPA. English and Spanish product labels/help are live; imported names and administrator-authored data are not translated. The workbook is another presentation of the same analysis, not a separately computed answer.

**Upcoming score-settings safeguard:** each report/export request rereads the effective settings before joining or reusing cached analysis. Unreadable configured Table storage causes a fail-closed report error (**HTTP 503**, `copilotAdoptionSettingsUnavailable`), not substitution of defaults or a stale cached score. Storage opening/read/save has a **ten-second deadline**. A page already open keeps its calculated settings until refreshed. If a save times out, reload current settings/history before retrying: the write may have completed.

This architecture explains why **healthy imports, retained history and known settings come before interpreting a chart**. A cached analysis is neither live telemetry nor a permanently frozen historical baseline.

## Is use becoming a habit?

### Pick the population and dates

Open **Copilot Adoption → Executive view**, read the period/source banner, then use **Analyst view** for detail and the **ⓘ** explanation beside each figure.

| Measure | Numerator and denominator | Unit and window | Operator interpretation |
|---|---|---|---|
| **Adoption rate** | Active scored seat holders ÷ all scored seat holders | Percentage in the selected period | Any observed in-period use, not sustained habit |
| **Habit rate** | Scored seat holders in Established or Champion ÷ all scored seat holders | Percentage in the same period | Crossing a weighted engagement threshold, not just opening Copilot frequently |
| **Average adoption score** | Sum of scored seat holders' scores ÷ scored seat holders | Score points, 0–100 | A population average; read its band distribution and coverage too |
| **Unweighted frequency buckets** | Active people in each bucket ÷ active people, separately for licensed/unlicensed use | Distinct UTC active days restated to a 28-day month | Frequency only. Not the denominator of the headline habit rate |

The headline rates divide by **people actually scored**, not purchased seat capacity. The defaults cap licensed-user detail, unlicensed-use detail and licence candidates separately at **50,000 each**. A capped read can therefore report a plausible percentage over only a subset: keep **scored users, seat holders and cap warnings** together. Do not extrapolate that subset to the whole organisation.

For rolling 7/28/90/180-day reports, seat membership is today's. Historical ranges use people with a recorded Copilot-seat assignment overlapping that range and adjust expected active days for held days. Licence history starts at the first completed post-upgrade refresh, not at tenant creation. Earlier ranges can be approximate; current department, manager and account attributes remain current even for historical periods. Named action lists are withheld for past ranges. See [reporting-period guidance](Copilot%20Adoption%20User%20Guide#choosing-the-reporting-period).

### What the engagement score really does

Audit evidence is preferred. Microsoft's licensed-user detail can supply fallback evidence when audit data is absent or has no signal for a person Microsoft reports as active. Its period can differ; the source is recorded. **Fallback prompts are not added to audit interaction totals.** A last-activity date can establish use even when counters are missing; it cannot establish detailed intensity.

With the default rules, the components are:

| Component | Calculation, capped at one | Default assumption |
|---|---|---|
| **Frequency, F** | Active days ÷ expected active days | Expected days = selected days × 5/7 × 60%, with a minimum of one. Early observation/account-age and available historical seat-held days can prorate it |
| **Depth, D** | `min(1, interactions / activeDays / 5) × min(1, activeDays / 3)`; zero when there are no active days | Five interactions per active day earns full intensity credit **only after three active days**. The second factor downweights a one-afternoon experiment |
| **Breadth, B** | Distinct Copilot surfaces used ÷ 3 | Three surfaces earns full breadth credit; this is app/surface breadth, not distinct agents |

```text
score = 100 × (frequencyWeight × F + depthWeight × D + breadthWeight × B)
              / (frequencyWeight + depthWeight + breadthWeight)
```

Default weights are **50% / 30% / 20%**. The working-day denominator is a normalisation assumption, not a calendar of each person's holidays, shifts, part-time work or actual time at work.

| Band | Default rule | Use it for |
|---|---|---|
| Champion | Score at least 75 | Review potential advocates |
| Established | Score at least 50, below Champion | Habitual in this model |
| Developing | Score at least 25, below Established | Broaden/deepen useful scenarios |
| Trialling | Some period use, score below 25 | Build a first repeatable habit |
| Dormant | No period use, but earlier use in the available history | Investigate why use stopped |
| Never used | No use seen in the available history | Check onboarding, source coverage and whether the seat is needed |

**Active means any of Trialling, Developing, Established or Champion. Habitual means Established or Champion.** The prior-use check normally reaches back **365 days**, limited by available retained evidence. Dormant/Never used are absence-of-observed-use classifications, not proof of zero business value or lifetime non-use.

The unweighted buckets use `round(activeDays × 28 / periodDays)`, with any observed use placed at least in the first bucket: **1–5 Infrequent, 6–10 Moderate, 11–19 Frequent, 20+ Daily**. A person can be Daily by frequency but not habitual by weighted score.

**Upcoming configurability is limited to six controls:** three whole-percentage weights totalling 100, and Developing/Established/Champion thresholds with `1 ≤ Developing < Established < Champion ≤ 100`. Active-day targets, depth confidence/targets, frequency buckets, reclaim rules, agent caps and Cowork tiers are **not** exposed by that editor. Changing the Established threshold changes the habit rate; changing weights can also move downstream readiness scores. Record the effective settings before comparison.

### Turn the finding into an action

Use the **Enablement plan** for the size of each job, then its drill-through to the matching authorised people list. Low frequency suggests finding a useful recurring scenario; adequate frequency but narrow breadth suggests a second app; Champions may be advocates. A score is the evidence for a discussion, not the training plan itself.

In **Unlicensed usage**, frequent Chat use is observed demand. **Licence opportunities** separately combines capped Copilot Chat demand, Teams collaboration, email and document workload: default weights **35/25/20/20**, recommendation at score **50**. That is a licence-case model, not the licensed engagement score or proof that buying a seat will improve output.

Review reclaim exclusions, account/seat tenure uncertainty, source-window mismatch and support needs before any licence action. The solution recommends; it does not buy, revoke licences or change a spending policy.

The upcoming action plan links the Work Trend Index under **Build a first habit** and **Recruit as advocate**. These links are guidance, not score targets. Built-in link titles use stable translation keys in English/Spanish; tenant data stays unchanged and workbook/source guidance titles remain English.

## Are agents becoming part of work?

The additions in this section require the **upcoming Framework release**. Start on **Copilot Adoption → Agents**, then read the related department figures in **Analyst view**.

### First, establish origin and the counted unit

**Origin** answers who made an agent: Customer-built, Microsoft or Unknown. **Kind** answers whether it is declarative, custom-engine or unknown; it is relevant to the separate credit-estimation rules. One is not the inverse of the other.

The classifier uses recognised identifier shapes and a conservative vetted first-party list. A stored `is_custom_agent = 1` can settle an otherwise unrecognised origin; an old `0` or `NULL` cannot prove it is Microsoft's. In particular, a SharePoint/declarative shape does not prove customer origin. Never use “not Microsoft” or a flag's negation as a customer-built definition. See [agent classification](Copilot#agent-type-who-made-it-and-what-kind-it-is).

**One user-initiated turn can have several audit records.** The importer preserves runtime/client records and Teams echoes, but records known duplicate constituents so agent-use reports count the logical turn once:

- Microsoft 365 Copilot and Copilot Studio runtime twins are paired by agent, user and conversation with a bounded timing match, one-to-one. The client record is the counted record; an unpaired runtime turn remains counted.
- Teams runtime echoes within the documented ten-second rule are treated as part of the previous turn. A genuine very fast second prompt can therefore be merged too.
- **Copilot Studio maker testing is retained but excluded from agent adoption, reach, growth and verdicts.** It can still be Copilot use for the maker's own overall activity.

Records imported before conversation IDs were captured are **not retrospectively paired by the migration**. Only revisited look-back records can acquire that information. An upgrade can lower counts through a counting correction, not an adoption decline. Read [turn-counting and historical limits](Copilot#how-a-copilot-studio-agents-turns-are-counted) before comparing builds.

### Separate breadth, depth, builders and reach

For the tenant/department breadth and depth figures, **only verified customer-built agents count**. Microsoft's agents and unknown origins are excluded; the unknown-origin agent count makes that evidence gap visible.

The per-person denominator is **active audit-visible Copilot users**: active audit-sourced seat holders plus observed unlicensed Chat users in scope. Seat holders known only from Microsoft's usage report are excluded from both sides because that source cannot identify their agents.

| Figure | Calculation and unit | Window/scope and operator use |
|---|---|---|
| **Departments with an agent user** | Departments containing at least one customer-built-agent user ÷ eligible departments × 100 | Selected adoption period. Eligibility is at least the segment minimum of seat holders **or** active unlicensed users, default five; people without a department are not a department. Use this as organisational spread |
| **Active users who used an agent** | Distinct people using at least one counted agent ÷ active audit-visible users × 100 | Same period/population. A person using several agents counts once; use this as user reach |
| **Distinct agents per 100 active users** | Distinct counted agents × 100 ÷ active audit-visible users | Same period; this is estate variety relative to active people, not the average number each person used |
| **Interactions per active agent** | Counted interactions with those agents ÷ distinct counted agents | Same period; read alongside reach so one busy local agent is not mistaken for broad adoption |
| **Agent builders** | Distinct people with create, publish or share authoring events; a people count, not a rate | Independent Power Platform evidence in the selected period: `BotCreate`, `BotUpdateOperation-BotPublish`, `BotUpdateOperation-BotShare`. Topic/component/settings edits do not qualify |
| **Reach and home share, per inventory agent** | Departments containing its users; home department chosen by most distinct users, then interaction count/alphabetical tie-break; home share = its users in that department ÷ its users | Latest/as-of-now inventory period, not historical reconstruction. A low home share can identify a workflow that spread beyond its main department |
| **Agents used in three or more departments** | Count of customer-built inventory agents meeting that reach; unknown-origin cases counted separately | Latest inventory scope. A count of agents, not a count of departments or an effectiveness score |

Department rows below the segment minimum are suppressed; their people can still contribute to tenant totals. Displayed department lists are also top-N views, default ten; they are not a complete directory. The inventory defaults to at most **5,000 agents**, so inventory-based reach totals can be a floor. **Home department is named only when at least the segment minimum of that agent's users are in it**; below that, the name is withheld even if the share is shown. No builder is named.

**Builders are not joined to the agents they built.** Authoring bot IDs, audit agent identifiers and licensing resource IDs are not proven equivalent. Counts shown beside one another do not establish ownership or a name-based identity join.

Breadth/depth/builders follow the filtered people scope. Inventory reach stays tenant-wide and as-of-now, including when a historical adoption range is selected. Check scope notes before putting the two side by side.

Failed reads, unresolved origin data or more than **1,000,000 agent–person pairs** withhold the affected measurements rather than score a partial pair set as complete. Builder evidence is checked independently: a quiet Copilot period need not hide authoring activity. If no authoring event has ever been imported, builders are unmeasured, not “zero makers”.

### Compare your own settled agent growth

Use the **Agents** growth line and the workbook's **Agent growth** sheet. This is a fixed-horizon analysis, independent of the adoption period selector.

| Contract | What to retain when quoting it |
|---|---|
| Time windows | **14 consecutive closed 28-day UTC windows**, ending today minus the settling lag, default three days. Window **0** is latest; window **13** starts **364 days** earlier, preserving weekdays. The complete series spans **392 days** |
| Active agent | Verified customer-built agent with at least one counted, non-maker-test user-initiated turn in that window |
| Other figures | Distinct agent users, counted agent interactions, interactions ÷ agent users, and unknown-origin agents excluded from the counts. Units are agents, people, turns and turns/person respectively |
| Coverage test | A window needs some Copilot audit data inside it and retained audit history reaching its first day. Otherwise its usage figures are blank. This is a coverage test, **not proof that every event/day arrived** |
| Observed zero | A covered window can have Copilot use but no qualifying customer-built-agent use: zero active agents is then an observed result. No source data or partial initial history is not zero |
| Selected-period independence | A quiet selected adoption period does not discard growth evidence in these settled windows. The growth step probes its own history |
| Separate billing evidence | Distinct Copilot Studio licensing-resource agents with positive billed credits in each window. No billing rows leaves a blank. Billing can represent conversational or autonomous execution; it does **not** count autonomous runs |

For a self-comparison, divide **window 0 active agents by window 13 active agents**, only if both are measured and the earlier count is greater than zero. A percentage change is `(ratio − 1) × 100`. A synthetic Contoso example of 20 versus 10 agents is **2× / +100%**, not evidence of being behind Microsoft's 15×. A zero earlier denominator does not produce an infinite growth claim.

**Never sum the audit and billing series.** They overlap, use different identifiers and cannot be de-duplicated agent-for-agent. Billed agents are separate evidence of consumption, not an exact autonomous count. Cowork interactions likewise do not supply scheduled-task/autonomous-run counts.

Retain at least **392 days of the relevant audit and billing facts** for the full series, within your approved retention policy. Longer installation age alone is insufficient if facts were deleted. There is no saved growth result to recover after deletion; keep baseline workbooks. See [growth definitions and retention](Copilot%20Adoption%20Tool#agent-growth-year-on-year).

### Distinguish an agent that exists from one that ran

The usage inventory lists agents evidenced by activity, not every package that exists. The optional **Administration → Manage → Agent 365 catalogue** supplies the complementary package-management view, subject to its Agent 365 licence and application consent.

In that catalog, an explicitly provided `lastUsedDateTime: null` means **Never used** as reported by Microsoft. An absent usage field means **Usage not reported**, not never used or zero. Active-user/session values keep the API's own units and coverage; do not merge them with audit turns or billed credits.

The catalog is **read-only**. It does not block/retire packages or infer owners, and it does not prove package/audit identity from a matching name. Dates are normalised to UTC on reading/serialization; existing stored ticks are not repaired or shifted by a data migration. Review latest-attempt versus last-success status before using an older completed snapshot. See [Agent 365 Package Catalog](Agent%20365%20Package%20Catalog).

## Are managers and leaders participating?

These are two **different upcoming comparisons**, not a survey about whether employees feel supported.

### Managers' own activity and their direct reports

Use the Executive/Analyst manager line and the department table. A people manager is someone who currently directly manages at least one **enabled, scored licensed user**, with an enabled manager account. Managers can be licensed or unlicensed. Self-manager links and disabled accounts are excluded; hierarchy is never recursively expanded.

| Figure | Numerator / denominator | Interpretation and privacy boundary |
|---|---|---|
| Managers using Copilot | Active managers ÷ managers whose own status is known × 100 | Known activity can be licensed use or unlicensed Chat. Unknown managers are counted separately, never silently inactive |
| Team adoption by manager activity | Active licensed direct reports ÷ reports with known-active managers; separately the same for known-inactive managers | Percentage in the selected period. Reports with Unknown managers are in neither rate |
| Team habit by manager activity | Established/Champion reports ÷ those same report groups | Uses the same effective habit threshold as the headline |
| Licensed/unlicensed manager split | Repeat those report rates within each manager seat-status group | Compare licensed managers with licensed managers, and unlicensed with unlicensed, before interpreting the aggregate gap |

A manager's absence from a **complete** unlicensed usage list can establish no observed use; absence from a capped/failed/unavailable list cannot. Guests and unscored seat holders can also be Unknown. Check the Unknown counts and source warnings first.

Manager-use-dependent figures need at least the segment minimum of known-status managers, default **five**; rates also need at least that many reports. Department rows inherit their segment suppression/caps. Withheld values are blank. The modelling is aggregate-only and does not add a manager's own status to named accountability rows.

The relationship is **association, not causation**. Role, department, seniority, licence allocation and enablement can differ between the groups. Present a gap as a reason to investigate support and access, not evidence that an individual manager is failing.

### An explicitly chosen leadership cohort

An administrator can configure **Administration → Manage → Leadership group**, save it and request a membership read. The activity importer performs that read; the portal does not call Graph for it. The request and its acknowledged outcome are durable. Scheduled reads are due six hours after success or one hour after failure; a manual request queues the next available cycle. The web app caches membership/status for up to 60 seconds, so another instance can briefly show its preceding state.

The cohort contains **current direct user members** of the configured Entra group, matched to imported directory users, then restricted to scored Copilot seat holders. It does not expand nested groups, infer leaders from job titles or reconstruct historic membership.

The Analyst card compares leaders' adoption rate, habit rate and mean score with the **whole scored licensed tenant population**, with gaps in percentage/score points. It is not leaders versus a disjoint “everyone else” sample: leaders are included in the tenant comparator.

The effective privacy floor is **at least ten licensed leaders**, and also at least ten licensed people outside the cohort when that complement is non-empty. A zero complement is allowed; a small complement is suppressed to prevent subtraction identifying its members. All roles receive the suppression, including See PII. Narrowed views, pending/failed/stale membership and unavailable settings also withhold comparison.

The report names **no leaders or configured group**. Administration exposes configuration/status only; it does not grant named analytics access. Membership older than 72 hours is not compared, and the importer caps direct membership at 10,000 rather than accepting a partial group.

For consent, refresh/cache timings and status remedies, use [Copilot Adoption Leadership Comparison](Copilot%20Adoption%20Leadership%20Comparison). Keep its membership-read timestamp with any exported comparison; its workbook sheet is separate from Snapshot facts.

## What work are people asking AI to do?

Optional **Prompt categories** is an upcoming feature under **Reports → Copilot**, with configuration in **Administration → Prompt categories**. It can support a local question such as “which goals appear in the imported sample?”, not “which share of our workforce delegates successfully?”

**Categorisation is off by default**, independently of history import and model provisioning.

### The prompt-only, opt-in data flow

1. Graph interaction-history import reads eligible users' new interactions, using the configured pilot scope, least-recently-run rotation and per-cycle user cap, default **500 users**. The audit feed cannot provide prompt text.
2. Only after a **durably saved administrator opt-in**, user prompt text in importer memory is sent to the approved Azure OpenAI-compatible deployment. **Responses are never sent to the categorisation model.** A configured/provisioned model alone cannot authorise the calls.
3. The model returns one allowlisted category ID per submitted prompt. The importer stores category/version and optional administrator annotation against the interaction. It discards prompt text and model rationale/output; it creates no per-person category profile.
4. Aggregate reporting selects **one immutable taxonomy version** and applies global scope and privacy floors. Earlier categories keep their old meaning.

That discard rule applies to this enrichment, not every other data flow or the service provider's policies. Existing optional Azure AI Language enrichment is separate and can store extracted keywords. Prompts can contain sensitive text; categorisation is not a redaction service.

Review the actual model deployment's processing boundary, content filters, abuse monitoring/retention, network access, quotas and prices before enabling it. Global/Data Zone/regional deployment types have different processing boundaries; a resource address or private endpoint alone does not establish residency. Microsoft's [Foundry data privacy documentation](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy) explains the service-side rules. Keep a compatible deployment and runtime inference grant; do not confuse inference access with organisational consent.

### What the categories and charts mean

The default goal examples are meeting summaries, document editing, information lookup, content drafting, analysis, delegated research, delegated problem solving and Other. Administrators may replace these with their own approved goal definitions.

**Directing** and **Supervising** are optional **category-wide administrator annotations**. The model classifies the goal; it does **not** infer the human mode. Drafting/revising a specified output is a directing example; delegating an investigation and reviewing its recommendation is a supervising example. Either label may be too strong for a single prompt: use Unassigned where the category cannot establish it.

| Report property | Actual contract | Limit on interpretation |
|---|---|---|
| Category mix | Counts of imported prompt classification facts for each reportable category in the selected version; the portal shows counts, not a workforce percentage | If you calculate a share, state the same-version displayed-count denominator and treatment of Other/Not classified. Suppressed groups mean it is not the full tenant total |
| Weekly trend | Prompt counts per category per Monday-starting UTC week, within the Reports month range | Uses Reports' one-to-six-month look-back, **not** Copilot Adoption's period selector. Partial/suppressed weeks are not a complete month or measured zero |
| Privacy | Version eligibility, each mix category and each weekly/category group need **ten distinct people after scope** | Small groups are omitted. No department or per-person category breakdown is offered |
| Other | No goal matched, or the returned category/JSON failed allowlist validation | A real fallback category, not proven “low-value work” |
| Not classified | Missing text, cap, refusal/filtering, timeout/rate limit/backend failure or unavailable processing | An operational outcome, not a task goal. Inspect health counters before using the mix |
| Taxonomy/model changes | Label/description/annotation changes create an immutable taxonomy version; a model change can alter predictions even within one version | Never mix versions silently or interpret a changed mix without recording model/settings |

The default cycle allows **1,000 prompts**, configurable 1–10,000 independently of directory size, in batches of at most ten, at most two in flight, with text truncated to 5,000 UTF-16 code units. This is the first eligible new text that fits the cycle, **not a random representative tenant sample**. Health counters separate submitted/classified/Other/Not classified/capped/failed documents and reported tokens; tokens are not a billing ledger.

**No historic recategorisation or replay:** discarded text cannot be reprocessed after a taxonomy change, cap or failed call. The usual watermark overlap de-duplicates already-imported interactions; it does not recover missing classifications. Disabling preserves historical facts and stops future opted-in cycles, not calls already submitted. Stop the importer if a current cycle must be halted.

The Copilot report is reachable with **history import on and audit import off**, without requesting audit/agent charts in that configuration. Reachability is not opt-in and does not remove the history permission/service-plan prerequisites.

Model accuracy is **not verified by the product's mocked fixtures**. Evaluate approved synthetic, hand-labelled examples on the actual model/deployment, including the languages and ambiguous goals you intend to use. See [Prompt Categories](Prompt%20Categories) for governance, versioning, cap/failure behaviour and evaluation guidance.

**O*NET-specific classification/fractional methodology and verified accuracy from #652 are not delivered.** Local categories cannot reproduce the report's percentages. Neither these annotations nor engagement scores implement the WTI four-mode framework.

## What governance signals accompany that use?

Use **Insights → DLP impact**. Copilot-embedded policy matches already use the Copilot audit feed; the turn-aware governance section requires the **upcoming Framework release**, healthy feeds and the normal upgrade chain.

| Signal | Numerator / denominator and unit | What it can and cannot tell you |
|---|---|---|
| Jailbreak flag | Turns with at least one true flag ÷ turns where the flag was reported true **or false**, × 10,000 | Microsoft's reported detection frequency, not all prompts tested or effectiveness of safeguards |
| Cross-prompt injection (XPIA) | Turns with a true resource flag ÷ turns with a reported resource flag, × 10,000 | Reported resource-injection signal. All-missing flags are outside both sides, not clean |
| Labelled resource use | Labelled resource accesses ÷ all observed resource accesses × 100, each full resource identity once per turn | How often observed grounding/access involves labelled content, not the proportion of the tenant estate labelled or proof of leakage |
| Model/plugin mix | Distinct turns naming each model/plugin ÷ all counted turns in the period × 100 | Reported tools/models in use. Several can occur in one turn and names can be missing; shares need not sum to 100% |
| Embedded DLP outcomes | Counts of resource × policy × rule matches, separated into blocked and audited-only | Policy outcome evidence. Simulation/audit-only is not a block; a permissions failure without policy detail is not automatically DLP |

The counted turn anchors date and user scope. Evidence on its duplicate constituents is preserved, including constituent evidence just outside the date boundary. Identical resources are reduced on **ID, name, site, type, label, action and list-item identity**, combining flags so a positive constituent is not lost. An inside echo does not bring an outside counted turn into the period.

**NULL is not clean.** With no reported flag there is no rate, not zero per 10,000. Read the reported-coverage count alongside the rate. Older records without captured flags remain unknown; upgrading does not manufacture a clean historical baseline.

Governance events are not proof that protected content actually leaked, output quality improved, or a control prevented every attack. Deferred DLP evaluation is also not an allowed outcome. Use the findings to review scenarios and policies through your compliance process, not to rank employees or certify security.

The separate optional `DLP.All` feed cannot attribute its records to Copilot agents. Do not join it by a displayed name or combine its totals with the embedded Copilot outcomes. Detailed setup/semantics are in [Copilot governance signals](Copilot#copilot-governance-signals).

## How does Microsoft's own tenant prompt figure fit?

The upcoming Executive/Analyst **Microsoft's prompt line** reads the tenant summary the importer already obtains from Graph **`getMicrosoft365CopilotUserCountSummary`**. It is Microsoft's licensed-user report, not an estimate from audit events.

| Displayed fact | How to use it |
|---|---|
| Prompts submitted | Microsoft's reported prompt total, in the source's unit |
| Prompts per active user | Microsoft's published average and active-user definition, not audit turns divided by this tool's users |
| Report date, period and version | The actual source refresh date/window. The importer requests v2 **D28**, with v1 **D30** fallback. The analysis chooses the stored period closest to 28 and its latest complete Any App summary; past ranges do not select a report dated after their end |
| Blank or absent | v1 has no prompt columns; missing fields stay blank. No imported summary means no line. An explicit reported zero stays zero |
| Tenant-wide scope | Narrowing adoption to a department/domain/people filter cannot narrow this aggregate source; the line stays labelled tenant-wide |

The [official Graph summary schema](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusercountsummary) has **no agent-count surface**. Do not call its prompt total “agent prompts” or the Work Trend Index's agent-use measure.

**Never add these prompts to audit interactions or equate them because both periods are 28 days.** Populations, units, refresh dates and sources differ. Per-user concealment can prevent identifiable fallback use; it does not make an identity-free tenant summary zero. See [Microsoft's tenant prompt figures](Copilot%20Adoption%20Tool#41-microsofts-tenant-prompt-figures).

## What can we say about time and productivity?

Stable build 1850 already has **three time-saved models**. All produce labelled ranges of hours, not measured minutes at work, currency, cost savings or ROI.

| Model and location | Inputs and algorithm | Population/window and confidence limit |
|---|---|---|
| **Seat holders' time saved (modelled)**: headline and Licensed users detail/workbook | Observed audit actions restated as `actions × 28 / periodDays`, multiplied by credits: Outlook **6 min/action**, Word/PowerPoint/Excel **6**, distinct Teams meeting **30 min/person/meeting**, other surfaces **0** by default; divide minutes by 60 | Existing seat holders for the report. Meetings take precedence; agents/Cowork and report-only users are excluded. The meeting credit is a fixed fallback, not imported meeting duration. Observed inputs do **not** make the resulting hours measured |
| **Licence estimate (modelled)**: Licence opportunities | Report-derived per-active-day meetings, sent/read email and documents restated to a 28-day working month, multiplied by visible assumed minutes per item; sum and divide by 60 | The labelled potential-seat cohort: recommended candidates, unlicensed Chat users or all candidates as offered. Dated workload evidence and candidate caps limit coverage; this forecasts what a licence might enable |
| **Cowork estimate (modelled)**: Cowork | For each workload kind: monthly volume × assumed delegable share × assumed minutes; sum and divide by 60 | The labelled readiness/workload cohort. Projected delegated tasks are a model, not observed completed or autonomous tasks, including for people already using Cowork |

The low end applies the shared conservative fraction, **50% by default**, to the high estimate. This is an assumption range, **not a statistical confidence interval**. Reader-entered time credits/shares stay in that browser tab and are carried into that reader's workbook; they are not the tenant-wide score-settings editor.

**Never add the three estimates together**, especially the licence and Cowork forecasts. They answer different decisions and can overlap in work. Copilot Adoption deliberately shows no monetary return. Microsoft's [assisted-hours methodology](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard#details-on-the-copilot-assisted-hours-metric) provides context for credits, not validation that your employees saved those hours.

A missing audit input or failed estimate query withholds the seat-holder estimate; a successful query with no credited actions can produce a real zero. A zero default credit for Chat means “uncredited by this model”, not “Chat has no value”.

Read **Cowork observed interactions**, **readiness predictions**, **projected tasks** and **billing** separately. No imported Graph Cowork-task report supplies an automation ratio, retention or scheduled-run counts here. Copilot Studio capacity is not Cowork funding/headroom. The estimates answer opportunity sizing, not realised productivity.

## Make the comparison repeatable

### Build a defensible baseline

1. Write down the **local question, eligible population, installed build, report period, filters, licence classification and effective settings**. Prefer equal settled windows when recent feed lag matters; do not assume a rolling window and a past settled range have the same population.
2. Check completed imports, source dates, history coverage, unknown origins/statuses, privacy floors and caps. Export **Excel report** before the intervention. Store it as organisational data, not in a public issue.
3. Run the intervention and document other changes: licence allocations, reorganisations, reporting configuration, model/taxonomy changes and the services made available.
4. Export a comparable follow-up. Keep **the same build, period length, scope and settings**. Use the Report/Settings sheets to establish that, not the filename alone. Read counts together with rates.
5. In the upcoming release, use [Compare-CopilotAdoptionWorkbooks.ps1 and its procedure](Copilot%20Adoption%20Tool#5d-taking-a-baseline-and-comparing-two-exports). It refuses mismatched build/settings/period length/scope unless deliberately forced. Dates can move; unequal lengths or changed filters cannot silently pass as fair comparisons.

The upcoming **Snapshot facts** sheet recursively exposes nested scalar facts under stable keys, preserving nullable values as blanks. Fixed breakdown members and list **counts**, not tenant names as keys, support comparison. A blank is unknown, not zero; a detail-list count can move because of a cap or access change. Workbook person sheets are separately capped at **20,000 rows by default**, without reducing aggregates over the scored population; read their truncation notes.

**Leadership comparison** has its own sheet and refresh timestamp, outside Snapshot facts and the comparison script. **Run diagnostics** has its own operational sheet, also outside comparable adoption facts. Prompt categories and DLP governance are separate reports; do not assume their results are in the adoption workbook.

The product keeps imported history, **not saved closed-period analysis/SQL views**. Re-exporting an earlier period under a new build can align counting rules if the evidence survives, but today's organisational attributes/leadership membership remain current and old unpaired rows cannot magically be reconstructed. A new build can change how usage is counted; that is not adoption growth.

### Add experience and outcomes outside the product

Use an approved survey to investigate useful scenarios, confidence verifying output, manager support and freedom to redesign work. Use approved operational measures for quality, turnaround or outcomes. Keep exact survey wording, recall period, respondent/eligible counts and response rate; compare only appropriate privacy-safe aggregates.

The solution **does not import a WTI questionnaire or join survey responses to people**. The [survey comparison guidance](Copilot%20Adoption%20User%20Guide#pairing-usage-with-an-employee-survey) recommends at least ten respondents, or a stricter approved floor, plus complementary-group protection. Survey percentages describe respondents; adoption percentages describe eligible analysed users. A local survey is not Microsoft's validated readiness index.

If usage and reported support both rise, the programme may merit further investigation. Changed access, population, work mix, response bias and concurrent interventions still prevent a causal conclusion.

## When a figure is blank

Do not replace a dash with zero in a presentation or spreadsheet.

| Symptom | Check first | Reader-safe conclusion |
|---|---|---|
| No scored seat population | Completed directory/licence import, included seat SKUs, scope and history | No usable denominator yet, not “nobody uses AI” |
| Growth window blank | Retained history reaches its first day, some Copilot data inside, successful source read | That window is unmeasured; no growth ratio |
| Breadth/depth/builders blank | Agent–person cap, origin read, period coverage, separate authoring import | Evidence missing/withheld, not zero workflows or makers |
| Manager or leadership comparison blank | Unknown/capped manager evidence; leadership pending/failed/stale read; small cohort/complement; narrowed scope | The comparison is not reportable; roles cannot override it |
| Category chart empty or gapped | History import and service plan, durable opt-in, compatible model, immutable version, ten-person floors and run counters | The sample is insufficient/withheld; not a complete zero-intent population |
| Microsoft prompt field blank | Source report version/date and a successful summary import | Microsoft did not supply that field; do not derive it from audit totals |
| Adoption report refuses after a settings read | Table endpoint/DNS/runtime permissions and ten-second deadline | Effective rules unavailable; cached/default substitution would be unsafe |
| Billing connection required or failed | The optional delegated administrator connection, consent, renewal and completed import phases | No usable consumption evidence, not zero billed use |

For an operational investigation, use [Monitoring](Monitoring), [Troubleshooting](Troubleshooting) and the linked feature setup pages. Do not post production workbooks, tenant identifiers, raw prompts, payloads, logs or unreviewed screenshots in public issues.

## Questions the product cannot answer

The evidence does **not** establish:

- Individual AI skill, confidence, human agency, critical thinking, training effectiveness, psychological safety or employees' feelings about managers.
- The Work Trend Index's organisational/individual readiness zones, survey impact scores or which employees are Frontier Professionals.
- That usage, manager participation or an intervention **caused** productivity, work quality, revenue, profit or business returns.
- Exact autonomous-run totals, a complete agent registry from audit activity alone, or verified authoring/audit/billing ownership joins.
- A security-effectiveness score, guaranteed safe output or proof of protected-content leakage from a flag/policy event.

These boundaries also apply to proposals:

| Proposal | Current boundary |
|---|---|
| [#649 — behavioural Transformation Paradox/readiness](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/649) | Not shipped as a readiness quadrant. This guide makes no product decision about it |
| [#652 — O*NET-specific intent methodology](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/652) | Formal/fractional mapping and verified accuracy are not delivered by the local categories |
| [#683](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/683) / [#684](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/684) — tuning | Upcoming delivery is three engagement weights and three band thresholds, not editable active-day/habit/reclaim/Cowork/agent-cap rules |

Use the report as a set of research questions and guidance. Do not claim a survey replica, a 15× tenant target or a match to publisher-global percentages.

## Sources and implementation evidence

**Official research and API contracts**, checked 11 October 2026:

- [2026 Work Trend Index report and methodology](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization): global telemetry versus self-reported survey, agent definition, O*NET fractional sample and conceptual modes.
- [Graph Copilot user-count summary](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusercountsummary): permission, D28/D30 versions, prompt fields and available surfaces.
- [Purview Copilot audit schema](https://learn.microsoft.com/en-us/purview/audit-copilot): resource, agent, message, model and policy evidence.
- [Agent 365 package list](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/copilotpackages-list): catalogue licence, application permission and API scope.
- [Foundry data privacy](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy): processing boundaries, filtering and service-side data handling.
- [Microsoft Copilot assisted-hours methodology](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard#details-on-the-copilot-assisted-hours-metric): context for a time-credit model, not measured tenant savings.

For technical verification, the following links pin the **prepared, upcoming Framework code at `f8182333`**, not a claim that it is a released build. Setup and on-screen method help remain the operator's primary references.

| Claim checked | Implementation evidence |
|---|---|
| Depth confidence, source fallback and activity bands | [Scoring](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionScoring.cs#L164-L222) |
| Scored-user denominator and no prompt/audit summation | [Summary calculations](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionService.cs#L1959-L2088) |
| Customer-built scope, active-user denominator and breadth/depth | [Agent calculations](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionService.cs#L2820-L2946) |
| Fixed settled growth, coverage and separate billed agents | [Growth windows](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionAgentGrowth.cs#L30-L215) and [billing SQL](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionSql.cs#L2120-L2146) |
| Leadership cohort/complement suppression | [Leadership comparison](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Common/Entities/LeadershipCohort/LeadershipAdoptionComparison.cs#L160-L248) |
| Prompt-only cap/opt-in and scoped, versioned ten-person groups | [Classifier](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/WebJob.Office365ActivityImporter.Engine/Graph/Copilot/InteractionHistory/PromptCategoryClassifier.cs#L222-L309) and [report SQL](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Common/Entities/PromptCategories/PromptCategoryReportSql.cs#L3-L23) |
| Reported-flag denominators and retained constituent/resource evidence | [Governance SQL](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Web/Controllers/DlpAPIController.cs#L794-L887) |
| Separate Cowork/licence forecast arithmetic | [Cowork model](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionScoring.cs#L1767-L1804) and [licence model](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionScoring.cs#L2073-L2158) |
| Recursive nullable facts, list counts and deliberate sheet exclusions | [Workbook facts](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f8182333e7f305bacaf853392cd11bb448949d3a/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionWorkbook.cs#L3302-L3450) |
