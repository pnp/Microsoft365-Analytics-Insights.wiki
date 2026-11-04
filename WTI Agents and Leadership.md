[Work Trend Index](Work%20Trend%20Index) → **WTI Agents and Leadership**

## Are agents becoming part of work?

The additions in this section require **Stable 1852**. Start on **Copilot Adoption → Agents**, then read the related department figures in **Analyst view**.

### First, establish origin and the counted unit

**Origin** answers who made an agent: Customer-built, Microsoft or Unknown. **Kind** answers whether it is declarative, custom-engine or unknown; it is relevant to the separate credit-estimation rules. One is not the inverse of the other.

The classifier uses recognised identifier shapes and a conservative vetted first-party list. A stored `is_custom_agent = 1` can settle an otherwise unrecognised origin; an old `0` or `NULL` cannot prove it is Microsoft's. In particular, a SharePoint/declarative shape does not prove customer origin. Never use “not Microsoft” or a flag's negation as a customer-built definition. See [agent classification](Copilot%20Agent%20Evidence#agent-type-who-made-it-and-what-kind-it-is).

**One user-initiated turn can have several audit records.** The importer preserves runtime and client records, but records known duplicate constituents so agent-use reports count the logical turn once:

- Microsoft 365 Copilot and Copilot Studio runtime twins are paired by agent, user and conversation with a bounded timing match, one-to-one. The client record is the counted record; an unpaired runtime turn remains counted.
- Records from the same app a few seconds apart, such as a second Teams runtime record, are **not** merged on timing alone: they can be distinct prompts, and both count. Stable 1852 merged Teams records logged within ten seconds; 1854 removed that rule, and the importer restores those old mappings itself over its next import cycles.
- **Copilot Studio maker testing is retained but excluded from agent adoption, reach, growth and verdicts.** It can still be Copilot use for the maker's own overall activity.

Records imported before conversation IDs were captured are **not retrospectively paired by the migration**. Only revisited look-back records can acquire that information. An upgrade can lower counts through a counting correction, not an adoption decline. Read [turn-counting and historical limits](Copilot%20Agent%20Evidence#how-a-copilot-studio-agents-turns-are-counted) before comparing builds.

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

Retain at least **392 days of the relevant audit and billing facts** for the full series, within your approved retention policy. Longer installation age alone is insufficient if facts were deleted. There is no saved growth result to recover after deletion; keep baseline workbooks. See [growth definitions and retention](Copilot%20Adoption%20Screen%20Reference#agent-growth-year-on-year).

### Distinguish an agent that exists from one that ran

The usage inventory lists agents evidenced by activity, not every package that exists. The optional **Administration → Copilot & reporting → Agent 365 catalogue** supplies the complementary package-management view, subject to its Agent 365 licence and application consent.

In that catalog, an explicitly provided `lastUsedDateTime: null` means **Never used** as reported by Microsoft. An absent usage field means **Usage not reported**, not never used or zero. Active-user/session values keep the API's own units and coverage; do not merge them with audit turns or billed credits.

The catalog is **read-only**. It does not block/retire packages or infer owners, and it does not prove package/audit identity from a matching name. Dates are normalised to UTC on reading/serialization; existing stored ticks are not repaired or shifted by a data migration. Review latest-attempt versus last-success status before using an older completed snapshot. See [Agent 365 Package Catalog](Agent%20365%20Package%20Catalog).

## Are managers and leaders participating?

These are two **different comparisons added in 1852**, not a survey about whether employees feel supported.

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

An administrator can configure **Administration → Copilot & reporting → Leadership group**, save it and request a membership read. The activity importer performs that read; the portal does not call Graph for it. The request and its acknowledged outcome are durable. Scheduled reads are due six hours after success or one hour after failure; a manual request queues the next available cycle. The web app caches membership/status for up to 60 seconds, so another instance can briefly show its preceding state.

The cohort contains **current direct user members** of the configured Entra group, matched to imported directory users, then restricted to scored Copilot seat holders. It does not expand nested groups, infer leaders from job titles or reconstruct historic membership.

The Analyst card compares leaders' adoption rate, habit rate and mean score with the **whole scored licensed tenant population**, with gaps in percentage/score points. It is not leaders versus a disjoint “everyone else” sample: leaders are included in the tenant comparator.

The effective privacy floor is **at least ten licensed leaders**, and also at least ten licensed people outside the cohort when that complement is non-empty. A zero complement is allowed; a small complement is suppressed to prevent subtraction identifying its members. All roles receive the suppression, including See PII. Narrowed views, pending/failed/stale membership and unavailable settings also withhold comparison.

The report names **no leaders or configured group**. Administration exposes configuration/status only; it does not grant named analytics access. Membership older than 72 hours is not compared, and the importer caps direct membership at 10,000 rather than accepting a partial group.

For consent, refresh/cache timings and status remedies, use [Copilot Adoption Leadership Comparison](Copilot%20Adoption%20Leadership%20Comparison). Keep its membership-read timestamp with any exported comparison; its workbook sheet is separate from Snapshot facts.

---

[Return to Work Trend Index](Work%20Trend%20Index) · [All topics in this guide](Work%20Trend%20Index#guide-topics)

[Previous: WTI Habit and Engagement](WTI%20Habit%20and%20Engagement) · [Next: WTI Prompts and Governance](WTI%20Prompts%20and%20Governance)
