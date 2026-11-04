[Work Trend Index](Work%20Trend%20Index) → **WTI Prompts and Governance**

## What work are people asking AI to do?

Optional **Prompt categories** (since 1852) appear on **Insights → Copilot → Prompt insights**, and are configured on **Administration → Copilot & reporting → Prompt categories**. It can support a local question such as “which goals appear in the imported sample?”, not “which share of our workforce delegates successfully?”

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

**Prompt insights** is reachable with **history import on and audit import off**; in that configuration it shows the categories without the audit-based phrase, sentiment and language charts. Reachability is not opt-in and does not remove the history permission/service-plan prerequisites.

Model accuracy is **not verified by the product's mocked fixtures**. Evaluate approved synthetic, hand-labelled examples on the actual model/deployment, including the languages and ambiguous goals you intend to use. See [Prompt Categories](Prompt%20Categories) for governance, versioning, cap/failure behaviour and evaluation guidance.

**O*NET-specific classification/fractional methodology and verified accuracy from #652 are not delivered.** Local categories cannot reproduce the report's percentages. Neither these annotations nor engagement scores implement the WTI four-mode framework.

## What governance signals accompany that use?

Use **Insights → DLP impact**. Copilot-embedded policy matches already use the Copilot audit feed; the turn-aware governance section requires **Stable 1852**, healthy feeds and the normal upgrade chain.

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

The separate optional `DLP.All` feed cannot attribute its records to Copilot agents. Do not join it by a displayed name or combine its totals with the embedded Copilot outcomes. Detailed setup/semantics are in [Copilot governance signals](Copilot%20DLP%20and%20Governance#copilot-governance-signals).

## How does Microsoft's own tenant prompt figure fit?

The Executive/Analyst **Microsoft's prompt line** in 1852 reads the tenant summary the importer already obtains from Graph **`getMicrosoft365CopilotUserCountSummary`**. It is Microsoft's licensed-user report, not an estimate from audit events.

| Displayed fact | How to use it |
|---|---|
| Prompts submitted | Microsoft's reported prompt total, in the source's unit |
| Prompts per active user | Microsoft's published average and active-user definition, not audit turns divided by this tool's users |
| Report date, period and version | The actual source refresh date/window. The importer requests v2 **D28**, with v1 **D30** fallback. The analysis chooses the stored period closest to 28 and its latest complete Any App summary; past ranges do not select a report dated after their end |
| Blank or absent | v1 has no prompt columns; missing fields stay blank. No imported summary means no line. An explicit reported zero stays zero |
| Tenant-wide scope | Narrowing adoption to a department/domain/people filter cannot narrow this aggregate source; the line stays labelled tenant-wide |

The [official Graph summary schema](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusercountsummary) has **no agent-count surface**. Do not call its prompt total “agent prompts” or the Work Trend Index's agent-use measure.

**Never add these prompts to audit interactions or equate them because both periods are 28 days.** Populations, units, refresh dates and sources differ. Per-user concealment can prevent identifiable fallback use; it does not make an identity-free tenant summary zero. See [Microsoft's tenant prompt figures](Copilot%20Adoption%20Source%20Reference#41-microsofts-tenant-prompt-figures).

---

[Return to Work Trend Index](Work%20Trend%20Index) · [All topics in this guide](Work%20Trend%20Index#guide-topics)

[Previous: WTI Agents and Leadership](WTI%20Agents%20and%20Leadership) · [Next: WTI Outcomes and Comparisons](WTI%20Outcomes%20and%20Comparisons)
