[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Agent Measures**

### 3.9 Agent breadth and depth, builders and reach

**Available in 1852.** Paired audit records count as one turn, and Copilot Studio maker testing is excluded from the agent-use grain. This applies to breadth, depth, reach and the growth series, not just the agent inventory.

Agent adoption grows in two different shapes: **breadth** (agents used in many departments) and **depth** (people relying on many agents in a few). The two call for different programmes — breadth needs reach, depth needs more agents on the workflows people already use — so the tool reports both, tenant-wide and per department, beside who builds agents and how far each agent has spread. Figures, not charts: they are columns of the existing department and agent tables, and tenant-level values on *Snapshot facts*.

**Which agents count.** **Customer-built agents only** — the agents the organisation built itself, which is what the 2026 Work Trend Index counts. Microsoft's own agents are left out by design. Each agent's origin comes from its stored id through the same classifier as the Agents tab's *Type* column (#639), so an agent past the inventory's row cap, or one that has gone quiet since a past period, is still placed. An agent of **unknown origin** is not counted either — the classifier never guesses — and the page and workbook say how many were left out (`agentUnknownOriginAgents`, `agentsInThreeOrMoreDepartmentsUnknownOrigin`), so a reader knows the figures are a floor. The scope is named next to every figure (*Agents counted: customer-built agents only…*) and carried in `agentFiguresScope`. Per-agent reach is shown for every agent in the inventory; only the tenant counts are scoped. If the origins cannot be read, breadth and depth are left blank rather than counted over no agents.

**The population.** Every per-person figure is over the **active Copilot users the audit log can see**: seat holders whose Copilot activity comes from the audit log, plus every unlicensed Copilot Chat user. Seat holders scored from Microsoft's usage report are left out of *both* sides of every ratio, because that report does not say which agents anyone used — counting them would read as "active, and never used an agent".

| Figure | Definition | Where it appears (*Snapshot facts* key) |
|---|---|---|
| **Departments with an agent user** | Departments with at least one person who used an agent in the period ÷ departments counted. A department is counted when it has at least `minSeatsPerSegment` Copilot seat holders or that many active unlicensed users — the rule that gives it a row in the department table. People with no department are not a department | Department card, workbook (`agentBreadthDepartmentsWithAgentUsers` ÷ `agentBreadthDepartments` = `agentBreadthDepartmentPct`) |
| **Active users who used an agent** | People who used at least one customer-built agent ÷ active users, as defined above | Department card and the table's *Using customer-built agents* column (`agentBreadthAgentUsers` ÷ `agentActiveUsers` = `agentBreadthUserPct`) |
| **Distinct agents per 100 active users** | Distinct customer-built agents those people used × 100 ÷ active users | Department card and table (`agentDepthDistinctAgents`, `agentDepthAgentsPer100ActiveUsers`) |
| **Interactions per active agent** | Their interactions with those agents ÷ distinct agents | Department card and table (`agentDepthInteractions`, `agentDepthInteractionsPerActiveAgent`) |
| **Agent builders** | People who created, published or shared a Copilot Studio agent in the period — Microsoft's authoring operations `BotCreate`, `BotUpdateOperation-BotPublish` and `BotUpdateOperation-BotShare` from the Power Platform audit feed. Editing a topic, component or setting does not count | Department card and table's *Agent builders* column (`agentBuilders`) |
| **Reach** (per agent) | Departments with at least one of its users in the period; its **home department** — the one most of its users are in (ties go to more interactions, then alphabetical order); and its **home share** — the share of its users in that department. A low home share means a local win that has spread | Agents tab inventory, workbook *Agents* sheet |
| **Agents used in 3 or more departments** | Customer-built inventory agents with reach of three departments or more; agents of unknown origin with that reach are counted separately | Department card, workbook (`agentsInThreeOrMoreDepartments`, `agentsInThreeOrMoreDepartmentsUnknownOrigin`) |

**Privacy.** Department rows below `minSeatsPerSegment` are suppressed as everywhere else, but their people still count in the tenant totals. An agent's home department is **named only when at least `minSeatsPerSegment` of its users are in it**; below that the share is still shown, because a share names nobody. Builders are only ever a count — no endpoint, export or telemetry event names one. Department names are tenant data: shown as stored, never translated, never a *Snapshot facts* key.

**Builders are not matched to the agents they built.** Copilot Studio identifies an agent by its bot id; the Copilot interaction log identifies it differently, and nothing proves the two identifiers equal (the same reason the agent-cost import keeps the licensing API's agent id unjoined). So builders are shown **beside** agent use, and the report does not say who built which agent.

**A quiet selected period does not hide builders.** Their authoring feed is checked independently of Copilot interaction activity. Available create/publish/share evidence can still produce a builder count when there are no selected-period Copilot interactions. That does not make unavailable selected-period reach or depth a measured zero.

**"Not measured" is not zero.** Each figure is blank when it could not be measured: the query failed, the agents' origins could not be read, the period has more than 1,000,000 agent–person combinations (a warning says the figures were withheld rather than computed from part of the data), or — for builders — no Copilot Studio authoring event has ever been imported, so a tenant without the Power Platform audit feed does not read as "nobody builds agents".

**Filtered views and past periods.** Breadth, depth and builders are narrowed to the people a filtered view selects, like every other per-person figure. Reach belongs to the agent inventory, so — like the inventory — it stays tenant-wide in a filtered view and, for a past period, describes the latest period.

**Cost.** One grouped pass over the period's Copilot interactions (`IX_copilot_chats_time_stamp_user_id` range seek, one row per agent–person pair, department ids from `users`), plus the Copilot Studio authoring events for builders; no new index. Measured on a synthetic 200,000-user tenant: 28 days, 10,896 logical reads and ~0.4 s including reading 250,000 pairs; 90 days, 32,637 reads and ~1.1 s for 683,000 pairs — the same reads as the existing *agent use by department* query. The builders query read 1,572 / 3,971 pages (28 / 90 days) on 3 million audit events.


---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Manager Reference](Copilot%20Adoption%20Manager%20Reference) · [Next: Copilot Adoption Source Reference](Copilot%20Adoption%20Source%20Reference)
