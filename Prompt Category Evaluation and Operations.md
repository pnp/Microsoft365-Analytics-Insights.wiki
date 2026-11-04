[Prompt Categories](Prompt%20Categories) → **Prompt Category Evaluation and Operations**

### Synthetic measurements, not model performance claims

The checked-in fixture evaluates the pipeline at 200,000 synthetic candidate prompts while allowing only 1,000 documents through, in batches of at most ten and concurrency at most two. Its token counts are mocked: 10,000 input and 1,000 output tokens. One local fixture run took **825 ms** to traverse all candidates and complete the 1,000 mocked submissions; that includes cap handling and simulated backend delays. **Those figures do not measure a real Foundry deployment's latency, tokenizer, throughput or semantic accuracy.**

A separate six-prompt, hand-labelled synthetic canned-response fixture intentionally misclassifies one analysis prompt as information lookup: **5/6 correct (83.3%)**. This proves the evaluation detects a known mistake; it is **not** a measured model accuracy claim. No configured test backend was available for a real-model accuracy evaluation. The report states that limitation beside the figures.

An opt-in LocalDB fixture also measures the actual scoped-report SQL against **200,000 synthetic people and 1,000,000 facts**, using the production column types and existing interaction date/user index shapes. Medians of three warm runs, with `OPTION (RECOMPILE)` and actual plan capture, were:

| Window | Query | Elapsed | Logical reads |
|---|---|---|---|
| 30 days | Category mix | 351 ms | 24,929 |
| 30 days | Weekly trend | 424 ms | 24,929 |
| 180 days | Category mix | 930 ms | 24,931 |
| 180 days | Weekly trend | 1,580 ms | 24,931 |

Plans used clustered index scans with merge joins and hash aggregation. The additive empty-table DDL took **39 ms** in this fixture, with no existing index rebuild; the categorisation tables used **170.5 MiB** at one million synthetic facts with unassigned human annotations. These are synthetic **baseline** measurements, not before/after claims or Azure SQL capacity guarantees. Re-run with representative retained volume and concurrency before expanding the pilot: the minimum-person privacy calculation deliberately scans qualifying facts, and costs grow with retained history. Each measured mix/trend read roughly **195 MiB** of logical pages; the API also separately discovers eligible versions. No performance-motivated schema change is included.

Before using category shares for decisions, run a governance-approved synthetic, hand-labelled evaluation against **your actual deployment**, including supported languages, ambiguous goals, injection attempts, long inputs, content-filter refusals and Other. Keep real prompt text out of this public repository. Record model/deployment settings, per-category precision/recall, confusion pairs, refusal rate and truncation effects out of band. Changing the model can change predictions even when the taxonomy version stays the same.

For cost planning, use the deployment's actual input/output token prices. A purely synthetic example of 1,000 prompts averaging 500 input tokens and five output tokens means 500,000 input and 5,000 output tokens, **plus the repeated taxonomy/system instructions**. Multiply those totals by the applicable per-million-token prices; do not mistake the small mocked fixture counts above for a production estimate. Global/Data Zone/regional deployment costs and quotas differ.

<a id="preparing-a-real-model-evaluation-unreleased-tooling"></a>
### Preparing a real-model evaluation

Released source in **1854**, [PR #758](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/758), includes `Benchmarks\Invoke-PromptCategoryEvaluation.ps1` and a .NET Framework evaluation runner. These are **source-tree developer tools, not an installer wizard or proof of model accuracy**. No accepted real-model accuracy result is established; #686 stays open. Controlled-response tests prove evaluator mechanics, not semantic accuracy.

The frozen `fictional-intents-v1` corpus contains **41 fictional, manually labelled prompts** in English, Spanish and Greek, covering all eight default categories, ambiguous goals and untrusted/injection-shaped inputs. The runner uses the production category-only backend and inference contract. It does not train on the examples, read tenant prompts, open the analytics database or change the saved taxonomy.

Use `.\Benchmarks\Invoke-PromptCategoryEvaluation.ps1 -PrepareOnly` to prepare without calling a model. Set `PROMPT_EVAL_OUTPUT` to a new file in an existing private directory outside every Git worktree. Preparation records the frozen dataset/taxonomy hashes, category/language/challenge coverage and request/output limits. It reads no credentials and contains **no predictions or accuracy evidence**.

Before inference, an administrator must identify and approve an **existing** compatible model deployment and its data boundary, supply credentials privately, and verify the model name/version. The wrapper requires `-AuthorizedSyntheticOnly` and the process authorization flag `PROMPT_EVAL_AUTHORIZED=yes`; neither constitutes organizational consent on its own. Endpoint, deployment, model/version, authentication and output location are process environment settings, never checked-in configuration. Also supply `PROMPT_EVAL_CURRENCY`, `PROMPT_EVAL_APPROVED_MAX_COST` and `PROMPT_EVAL_MAX_COST_PER_HTTP_ATTEMPT`. Amounts use a decimal point, not a comma or grouping separator. The approved positive ceiling must cover every permitted attempt at the operator's conservative per-attempt quote, including all input and 500 output tokens per attempt. Missing or insufficient approval is rejected before constructing the backend. **This validates an approval envelope, not Azure pricing or actual billing.**

The default authorization budget is **50 prompts and ten HTTP attempts**. The fixed corpus needs five sequential batches of at most ten prompts; a key-to-Entra authentication fallback can use one extra attempt per batch. There is no outer or throttle retry loop. Each batch has the production 20-second deadline, with a five-minute overall deadline. These are exposure and request bounds, **not a hard currency cap**. Windows execution policy or endpoint protection can prevent a locally built runner from starting; a successful build or fixture test must not be reported as a completed model run.

Keep the JSON report in a new file in an existing private directory **outside every Git worktree**. The runner rejects junctions and symbolic links anywhere in the output path and checks the path again before writing, using the same preflight as historical-repair checkpoints. It records dataset/taxonomy hashes, operator-supplied model/version metadata, inference parameters, per-category support and precision/recall/F1, macro recall/F1, confusion, overall versus conditional accuracy, Other/unknown and Not classified rates, distinct failure outcomes, token usage and request/elapsed counters. Verify the model metadata out of band; the runner cannot attest it. Language/challenge slices and false-Unknown rates make uneven coverage visible. Overall accuracy and recall/F1 include failures; conditional classified accuracy excludes them. Per-sample results contain stable ids, not prompt text, raw responses, reasoning, credentials or deployment identities. A successful exit means the run completed with valid category decisions; it is **not an accuracy threshold**.

This small purposive corpus is not representative tenant traffic. Its translated examples are correlated, labels have a single curator, ambiguous intents are contestable, and one temperature-zero run does not establish reproducibility or load performance. Samples are grouped by intent: an early transport failure can leave later categories unsent, so inspect coverage rather than only averages. Agree quality criteria before inference. Publish only reviewed, privacy-safe aggregate findings with those limitations; never publish the raw private report or substitute fixture scores for model-quality evidence. Both synthetic generator paths have SQL report regressions, but their deterministic categories are not model predictions and do not recategorise historical tenant prompts.

### Governance boundaries that remain operator responsibilities

The product's saved opt-in is not a legal/privacy approval ledger: record the organisation's approval and processing boundary out of band. It does not enforce deployment geography or record approval actor/time. The import cap is per cycle, not daily, tenant-wide, distributed or monetary; explicit administrator test submissions bypass import counters and that cap. The evaluator's approval envelope does not change production spending controls. Minimum-person suppression is not differential privacy or protection against every overlapping-cohort inference.

## Reports, health and retained data

**Insights → Copilot → Prompt insights** (`#/insights/reports/copilot-prompts`) shows category mix and weekly trend for the selected immutable version. The portal's global report scope is applied on the server. Every category mix and weekly group needs **at least ten distinct people**; smaller groups are omitted, never zeroed. No department or per-person category breakdown is offered. Suppressed groups, failed enrichments and capped coverage mean displayed counts must not be presented as tenant-wide totals.

**Prompt insights is available when the interaction-history import is enabled even if the Copilot audit import is off**. In that history-only configuration it shows the categories but not the phrase, sentiment and language charts, which come from the audit-report endpoint. This only makes the existing aggregate report reachable: it does not enable history import, categorisation or raw-prompt processing consent. Classification still needs the separate durable opt-in and backend described above. If both history and audit imports are off, the page is absent.

**Health → Prompt categories** and the administration editor show the latest ten import runs: documents sent/classified, Other, Not classified, capped/failed documents, reported input/output tokens and a translated operational reason. No prompt, model output, exception message, key or endpoint is included in those counter records.

The additive SQL tables are:

* `copilot_prompt_taxonomies`: immutable taxonomy version and administrator category definitions, not prompt content.
* `copilot_prompt_classifications`: one fact per interaction, stable category id, version and nullable administrator human-mode annotation.

Operational run counters live separately in the `PromptCategories` partition of `AnalyticsState` Azure Table storage, in a bounded `runs` entity containing the newest ten cycles. They are not joined to SQL or deleted with import logs. Counter writes fail open so a Table-storage outage does not fail an otherwise successful import; without durable storage, importer counters are process-local and the portal does not offer durable run history.

The operator-run retention script deletes classification facts before their interactions, with a cascading FK as a second guard. User-scope purge explicitly deletes the classification facts before interactions. Enabling categorisation does not schedule retention automatically. Taxonomies contain only administrator configuration; they are not individual usage records and remain available to interpret historical versions. Immutable SQL/Table taxonomy history has no automatic expiry or dedicated erase UI; do not remove shared definitions as part of a user's purge.

The migration creates **empty tables only**. No large table is rewritten or indexed, so upgrade time is expected to be seconds at 1M, 10M or 100M existing interaction rows, with short metadata locks rather than an online/offline index build. Fresh installations get these tables through the migration chain: the legacy `Create DB.sql` does not define their parent interaction-history tables either.

---

[Return to Prompt Categories](Prompt%20Categories) · [All topics in this guide](Prompt%20Categories#guide-topics)
