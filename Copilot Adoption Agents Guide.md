[Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) → **Copilot Adoption Agents Guide**

Screenshots illustrate the released UI with local fictional agent fixtures, not a live catalog, billing query or completed import.

### Agents

Your Copilot agent estate, with a **Keep / Review / Retire / New** verdict and a stated reason for each.

An agent appears only once it has been *used* — the audit log records agents that ran, not agents that exist. **New** agents (first seen recently) are exempt from review on purpose: a brand-new agent with two users has not failed, it has not started.

Three cards frame the estate before you get to the list. **Inventory health** is the size of the clean-up at a glance — every known agent gets exactly one verdict. **Where agent effort goes** shows how concentrated agent use is, which is usually a handful of agents carrying almost everything. **Agent usage by department** attributes that work to the people running it:

![Inventory health: every agent gets exactly one verdict](media/copilot-adoption-agents-00-inventory-health.png)

![Where agent effort goes: interactions per agent](media/copilot-adoption-agents-03-where-agent-effort-goes.png)

![Agent usage by department](media/copilot-adoption-agents-01-agent-usage-by-department.png)

The inventory uses a separate **as-of-now history window**, normally 120 days, not just the selected engagement period. It covers at least the selected rolling period and the configured retirement boundary plus one day. It is bounded by the documented row caps, not a complete catalog of agents that exist. **1854 retains inventory during quiet rolling periods**; a failed history probe flags incomplete figures rather than proving an empty estate.

Search by name/ID, filter by verdict or choose customer-built agents only. Search filters the loaded list rather than fetching a new complete estate. Long agent IDs are shortened; hover to read the full synthetic identifier:

![The agent inventory, with a Keep / Review / Retire / New verdict per agent](media/copilot-adoption-agents-02-agent-inventory.png)

The **Type** column says who made each agent: **Customer-built** (your organisation, in Copilot Studio for example), **Microsoft** (one Microsoft ships, such as Cowork), or **Unknown** when the audit log does not say — SharePoint agents, for example. Unknown agents are counted, not guessed: the *Active agents* card shows how many there are, and *Customer-built agents only* leaves them out. See [Agent type](Copilot%20Agent%20Evidence#agent-type-who-made-it-and-what-kind-it-is) for how each agent is classified.

**Heaviest agent users** is a targeted **See PII** ranking for licence/advocate review. It does not measure productivity; in filtered views its tenant-wide input cap can omit lower-ranked people. Use its scope/cap notes rather than quoting it as an exhaustive employee leaderboard.

**Counted turns, not raw rows.** A Copilot Studio turn can be audited by both runtimes; both records stay, while supported pairs count once. **Maker testing** is excluded from agent figures/verdicts, so test-only agents are not listed. **1854 removes timing-only same-host suppression**: genuine rapid prompts must not disappear merely for occurring within ten seconds. Retained evidence can still be incomplete; see [turn-counting rules](Copilot%20Agent%20Evidence#how-a-copilot-studio-agents-turns-are-counted).

Lifecycle verdicts are recommendations, not automatic deletion or proof of business value. Review current [governed thresholds](Copilot%20Adoption%20Settings), especially inactivity/newness, before interpreting a changed verdict. Origin (**Customer-built / Microsoft / Unknown**) remains independent of billing kind and credit estimates. Use [Agent Measures](Copilot%20Adoption%20Agent%20Measures) for breadth/depth/builders/reach and settled growth; billing evidence is a separate series, never added to audit activity.

---

[Return to Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide) · [All topics in this guide](Copilot%20Adoption%20User%20Guide#guide-topics)

[Previous: Copilot Adoption People Guide](Copilot%20Adoption%20People%20Guide) · [Next: Copilot Adoption Reviews and Exports](Copilot%20Adoption%20Reviews%20and%20Exports)
