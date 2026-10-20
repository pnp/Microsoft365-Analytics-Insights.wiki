> **Availability:** optional prompt categorisation is available, **off by default, since [Stable build 1852](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1852)**. This is an administrator-defined taxonomy, **not** completion of #652's O*NET-specific classifier or an accuracy claim. The evaluation tooling described below is separate, unreleased work.

See [Work Trend Index → What work are people asking AI to do?](Work%20Trend%20Index#what-work-are-people-asking-ai-to-do) for the operator interpretation: sampled goal counts and administrator annotations, not Microsoft's O*NET percentages or inferred human/agent working modes.

## Governance: a separate, explicit prompt data flow

Categorisation is **off by default**. A configured model alone does not enable it. An administrator must explicitly opt in under **Administration → Prompt categories** after confirming their organisation permits this data flow.

The feature is an optional prompt-only enrichment, with aggregate-only reporting and an administrator-defined taxonomy. You can use an existing deployment or explicitly enable the optional service in the installer. It does **not** perform response analysis, create per-person intent profiles, or implement the complete four-mode model proposed in #651.

The existing opt-in [interaction-history import](Copilot#copilot-ai-interaction-history-prompt-history) reads Microsoft Graph user prompts and responses. Categorisation sends **user prompts only** to the administrator's Azure AI Foundry model deployment while those prompts are in importer memory. **Copilot responses are never sent.** The audit feed cannot supply prompt text; it cannot provide categorisation coverage.

Categorisation stores a single allowlisted category id, the immutable taxonomy version and an optional administrator-assigned human-mode annotation. It stores **no prompt, response, rationale or model response** in SQL, Azure Tables or logs; the existing statistical/AI Language enrichments remain unchanged. Prompt contents can still contain names and sensitive information: this is **not** a PII-redaction service. The Azure service receives that prompt: assess the deployment's service-side content filtering, abuse monitoring, retention and applicable Microsoft data-processing terms separately. The categorisation no-text-retention rule is not a claim about the model service's own policies.

Global deployment types may process requests across Azure regions. Data Zone deployment types use their advertised EU or US boundary; regional deployment types use their advertised regional processing boundary. Choose and verify the actual deployment type and data boundary with your Azure administrator. A hostname, storage location or private endpoint does **not** prove the model's processing region.

The installer groups **Cognitive Services** and **Azure OpenAI** in its **Azure AI** tab, separate from the other Azure PaaS resources. The OpenAI section is specifically for the **prompt-categorisation service**: it provisions an optional Azure OpenAI account and model deployment, not a general-purpose deployment for other tasks or a full Foundry hub/project or agent platform. It also grants inference access and, when private networking is selected, creates the account private endpoint and the optional `privatelink.openai.azure.com` DNS zone. All tenant/resource values in any example below are synthetic.

### Optional installer-managed service

The installer option is **off by default**. Select **Enable prompt categorisation service**, supply a unique resource name, and review the deployment settings. The default deployment is `prompt-categories`, using `gpt-4o-mini`, the Azure default model version, regional `Standard` deployment SKU and capacity 1. Capacity units and throughput depend on the model; this is not a provisioned-throughput/PTU deployment. Regional availability, model availability, subscription access and quota can prevent deployment; the installer surfaces the Azure failure rather than substituting a different model or data boundary.

Provisioning creates or updates the configured account/deployment, grants the existing runtime service principal **Cognitive Services OpenAI User**, and sets `FoundryPromptCategorisationEndpoint` and `FoundryPromptCategorisationDeployment` on the web app (which also hosts the importer WebJob). It clears `FoundryPromptCategorisationKey` so authentication uses the runtime Entra credential. These settings identify this task-specific deployment, leaving future deployments for other tasks separate. Existing accounts with the configured name must be OpenAI accounts.

Disabling this installer option and applying an upgrade clears the three installer-managed prompt-categorisation runtime settings and their former `FoundryPromptEndpoint` / `FoundryPromptDeployment` / `FoundryPromptKey` aliases; it does **not** delete the account, deployment or historical taxonomy/classification data. This also clears manually supplied values for those settings, so reapply bring-your-own settings after an installer upgrade if that is your chosen configuration.

**Provisioning is not consent to send prompts.** The portal opt-in remains off on first use. Review governance, the taxonomy, sampling and costs, then enable it separately in Administration. Disabling/removing backend settings stops future model calls but does not rewrite a previously saved opt-in.

For an installer-managed deployment, no manual Foundry endpoint, key or web-app configuration is needed. Select **Azure AI → Enable prompt categorisation service**, enable **Targets → Copilot AI interaction history**, and after installation enable and save **Administration → Prompt categories → Enable Foundry prompt categorisation**. The Targets checkbox **Copilot interactions** is a separate audit-log import; it does not provide prompt text and is not enough for categorisation. The interaction-history import's Graph permission and other prerequisites still apply.

## Prerequisites and configuration

1. Upgrade the analytics database. `202610080900001_AddPromptCategories` follows **`202610071400001_CopilotTurnPairing`**, which follows `202610071200001_Agent365PackageCatalog` after `202610021200001_LicenceHistory`. Run the matching manual scripts in that exact order if not using the installer. All three scripts are attached to [Stable build 1852](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1852). See [the release upgrade checklist](Updating%20the%20solution). Each script applies/stamps or safely no-ops on rerun using its immediate predecessor's unchanged EF model snapshot.
2. Enable **Targets → Copilot AI interaction history** and grant its separate Graph application permission `AiEnterpriseInteraction.Read.All`. This is not the audit-log **Copilot interactions** checkbox. Configure `UserGroupsFilter` if a pilot is appropriate; user rotation and the existing per-cycle user cap still apply.
3. Either use the optional installer service above, or configure these **runtime importer App Service settings** for an existing compatible deployment:

   | Setting | Meaning |
   |---|---|
   | `FoundryPromptCategorisationEndpoint` | Azure OpenAI-compatible resource origin for prompt categorisation, for example `https://contoso.openai.azure.com/`. HTTPS port 443 only; no path, credentials, query or fragment. Azure `*.cognitiveservices.azure.com` resource origins are also supported when their deployments expose the compatible API. |
   | `FoundryPromptCategorisationDeployment` | Prompt-categorisation model deployment name, for example `prompt-categories`. The model must support strict JSON-schema structured output and `temperature: 0` on API version `2024-10-21`. Models that reject those parameters fail enrichment, not import. |
   | `FoundryPromptCategorisationKey` | Optional resource key for that endpoint, stored only as a protected runtime setting. Never put it in a taxonomy, source file or screenshot. |

   The web app and importer read the `APPSETTING_`-prefixed environment value first, then the plain environment value, then XML configuration. For existing feature deployments, the former `FoundryPromptEndpoint` / `FoundryPromptDeployment` / `FoundryPromptKey` namespace is accepted only if **all three** new settings are absent. Namespaces are never mixed: a partially migrated new configuration does not borrow an old endpoint or key. Installer upgrades write the task-specific settings and clear the aliases. Saved installer JSON uses the `FoundryPrompt*` properties below; runtime App Service names are a separate namespace.

   The importer uses the solution's existing runtime service principal through `ClientSecretCredential`, not managed identity or `DefaultAzureCredential`. Give it **Cognitive Services OpenAI User** on the model resource. A configured key is tried first; **any 401/403** switches that backend instance to Entra RBAC. DNS, timeout and service failures are not retried as authentication failures. Redirects are refused so credentials cannot be forwarded to another host.
4. The installer configures the web application's endpoint/deployment settings automatically for its managed service. For an existing deployment configured manually, set the corresponding values on the web application to allow the editor's initial opt-in. **No key is sent to or returned by the portal.** Portal readiness describes configuration, not a live connectivity or model-accuracy test; an existing opt-in can still be disabled if those settings are later removed.
5. Configure the solution's existing `Storage` connection string and give its runtime identity **Storage Table Data Contributor**. Configuration lives in the `AnalyticsState` Azure Table, partition `PromptCategories`, current row `current` and historical `taxonomy-<version>` rows. A missing storage connection has a process-wide memory fallback, but that fallback **cannot authorise categorisation or save an opt-in**. An unreadable or invalid configuration fails closed: no prompts are sent.
6. Open the administration editor, review the taxonomy and spending cap, then explicitly enable and save. Unsaved edits are not active. Saved changes take effect at the next import cycle: the current cycle keeps its captured opt-in, taxonomy and cap. **Stop the Office365ActivityImporter WebJob to halt a current cycle immediately.** Requests already submitted to the model service may still complete there. Administration app-role checks and the same-origin XHR requirement protect writes under the normal portal role-enforcement policy; leave `EnforcePortalRoles` enabled for governance. Administration does not imply See PII; this feature creates no per-person category API.

The optional service adds persisted installer settings for enablement, resource name, deployment name, model name/version and capacity. Stable build 1852 uses installer schema **3.3.0**: **3.0.0 → 3.1.0** added the Agent 365 toggle; **3.1.0 → 3.2.0** added Foundry fields. Older files still load with both new services off, and re-saving with the 1852 installer stamps 3.3.0. The hosting requirement remains **Windows / .NET Framework 4.8**, not .NET 10.

| Saved installer property | Default |
|---|---|
| `FoundryPromptEnabled` | `false` |
| `FoundryPromptResourceName` | empty |
| `FoundryPromptDeploymentName` | `prompt-categories` |
| `FoundryPromptModelName` | `gpt-4o-mini` |
| `FoundryPromptModelVersion` | empty — Azure default |
| `FoundryPromptCapacity` | `1` |

## Categories and versioning

The default synthetic preset includes examples of both human-mode annotations:

| Default categories | Illustrative human mode |
|---|---|
| Meeting summaries, document editing, information lookup, content drafting, analysis | Directing |
| Delegated research, delegated problem solving | Supervising |
| Other | Unassigned |

**Directing** means specifying a task and steering the output, such as drafting an email and revising its tone. **Supervising** means delegating work with more autonomy and reviewing the result, such as asking for an investigation, a checked fix and results for approval. The delegated categories explicitly describe this intent; broad task categories can still occur in either workflow.

These are illustrative category-wide administrator labels, not evidence that the user actually worked in that mode. A single prompt may not establish the distinction. The Human mode info tooltip explains both modes and their limitations; choose Unassigned where unsure. Names and descriptions for the built-in preset are translated in English and Spanish. Customer-edited names and descriptions remain exactly as entered, including Unicode. Existing saved taxonomies are not overwritten: the new preset appears on first use or after **Reset defaults and disable**, which also turns categorisation off.

An administrator can define 2–20 categories, including the reserved stable id `other` and product label **Other**. Each id is a short lowercase ASCII identifier; each Unicode name is at most 100 characters and its goal description at most 500. Define goals, not named people or personal profiles. The optional human-mode metadata is **directing**, **supervising**, or unassigned. The model never infers that metadata: the importer copies the administrator's category annotation.

**These labels are not the Work Trend Index's four modes.** There is no agent-intensity model, conversation-level human-intensity calculation or Asking/Delegation/Exploration/Collaboration score. This is the deliberately limited relationship to #651. The preset is also not a claim of implementing O*NET or reproducing Microsoft's WTI methodology.

Changing an id, label, description or human annotation produces a content-addressed taxonomy version. Changing the opt-in or spending cap alone does not. Labels used by old facts are immutable; reports require one version at a time and never silently mix them. Simultaneous editor saves are last-completed-save-wins, but cannot rewrite an old version's meaning. Reload before editing if another administrator may be working on it.

**Historical prompts cannot be recategorised.** Their text was discarded. A failed or capped classification is not retried automatically from stored text, and the ordinary watermark overlap de-duplicates an already-imported interaction before enrichment. Do not interpret a taxonomy edit as a backfill.

## Safety, cost and throughput controls

Each model request contains at most ten prompts, truncated to at most 5,000 UTF-16 code units without splitting a surrogate pair. Input is explicitly treated as untrusted data. The model receives **no tools**, no separately attached user identity, and no requested rationale. Strict JSON schema limits output to an allowlisted category-id array; the importer independently checks the exact input length and allowlist and never stores an unrecognised string. The schema follows [Azure's supported structured-output subset](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs#json-schema-support-and-limitations), which does not support array-length keywords.

* **Other** means no goal matched, or the returned category/JSON failed the allowlist validation.
* **Not classified** is operational: missing text, the per-cycle cap, service refusal/content filtering, timeout, rate limiting or backend failure. It is not a goal category and has no human-mode annotation.
* Disabling the feature preserves the existing interaction import and creates no classification facts.
* The cycle defaults to at most **1,000 prompts**, configurable from 1–10,000. This cap spans user chunks; it does not reset for every user.
* At most **two model batches** execute concurrently. Work is scheduled in bounded waves rather than creating one task per tenant user or prompt.
* A model request has a **20-second timeout**. A 429 stops new model batches for the rest of that cycle; at most the other in-flight batch may complete. There are no rate-limit retry loops. New interaction statistics still import; unsent prompts are marked Not classified and their text is discarded.
* A timeout, access denial or service failure also opens a per-cycle circuit breaker. A dead backend therefore delays an import by at most the already in-flight requests, rather than repeatedly spending the timeout on every batch. A refusal or content-filter finish reason inside a successful completion remains batch-specific. HTTP error bodies are never read, so a prompt blocked with HTTP 400 cannot be distinguished from another HTTP 400 failure: it is recorded as service failure and stops new batches for that cycle.
* A key-authentication refusal can cause one additional HTTP attempt for the same prompt batch. `Sent` counts unique submitted documents; HTTP-attempt counts and reported input/output tokens are separate counters. Failed service calls do not always return token usage, so reported tokens are a lower bound, not a billing ledger.
* SQL fact writes are batched through a JSON parameter in slices of 500, not per-prompt EF queries or `Add` calls. Configuration is read once per cycle.
* Health's classified/token counts describe model processing, not SQL commit confirmation. A `storage-failure` means interaction statistics remain but some category facts were not saved; those prompts are not replayed.

At the 200,000-user design point the existing Graph user cap remains the first boundary, and the prompt cap is independent of directory size. The sample is neither a census nor a statistically random sample: first eligible new prompts within a cycle consume the category budget.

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

### Preparing a real-model evaluation (unreleased tooling)

Merged into `dev` in [PR #758](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/758) for #686, this unreleased work adds `Benchmarks\Invoke-PromptCategoryEvaluation.ps1` and a .NET Framework evaluation runner. **These are not downloads in Stable build 1852, and no real-model accuracy result is available yet.** Controlled-response tests prove the evaluator's mechanics, not a model's semantic accuracy.

The frozen `fictional-intents-v1` corpus contains **41 fictional, manually labelled prompts** in English, Spanish and Greek, covering all eight default categories, ambiguous goals and untrusted/injection-shaped inputs. The runner uses the production category-only backend and inference contract. It does not train on the examples, read tenant prompts, open the analytics database or change the saved taxonomy.

Use `.\Benchmarks\Invoke-PromptCategoryEvaluation.ps1 -PrepareOnly` to prepare without calling a model. Set `PROMPT_EVAL_OUTPUT` to a new file in an existing private directory outside every Git worktree. Preparation records the frozen dataset/taxonomy hashes, category/language/challenge coverage and request/output limits. It reads no credentials and contains **no predictions or accuracy evidence**.

Before inference, an administrator must identify and approve an **existing** compatible model deployment and its data boundary, supply credentials privately, and verify the model name/version. The wrapper requires `-AuthorizedSyntheticOnly` and the process authorization flag `PROMPT_EVAL_AUTHORIZED=yes`; neither constitutes organizational consent on its own. Endpoint, deployment, model/version, authentication and output location are process environment settings, never checked-in configuration. Also supply `PROMPT_EVAL_CURRENCY`, `PROMPT_EVAL_APPROVED_MAX_COST` and `PROMPT_EVAL_MAX_COST_PER_HTTP_ATTEMPT`. Amounts use a decimal point, not a comma or grouping separator. The approved positive ceiling must cover every permitted attempt at the operator's conservative per-attempt quote, including all input and 500 output tokens per attempt. Missing or insufficient approval is rejected before constructing the backend. **This validates an approval envelope, not Azure pricing or actual billing.**

The default authorization budget is **50 prompts and ten HTTP attempts**. The fixed corpus needs five sequential batches of at most ten prompts; a key-to-Entra authentication fallback can use one extra attempt per batch. There is no outer or throttle retry loop. Each batch has the production 20-second deadline, with a five-minute overall deadline. These are exposure and request bounds, **not a hard currency cap**. Windows execution policy or endpoint protection can prevent a locally built runner from starting; a successful build or fixture test must not be reported as a completed model run.

Keep the JSON report in a new file in an existing private directory **outside every Git worktree**. The runner rejects junctions and symbolic links anywhere in the output path and checks the path again before writing, using the same preflight as historical-repair checkpoints. It records dataset/taxonomy hashes, operator-supplied model/version metadata, inference parameters, per-category support and precision/recall/F1, macro recall/F1, confusion, overall versus conditional accuracy, Other/unknown and Not classified rates, distinct failure outcomes, token usage and request/elapsed counters. Verify the model metadata out of band; the runner cannot attest it. Language/challenge slices and false-Unknown rates make uneven coverage visible. Overall accuracy and recall/F1 include failures; conditional classified accuracy excludes them. Per-sample results contain stable ids, not prompt text, raw responses, reasoning, credentials or deployment identities. A successful exit means the run completed with valid category decisions; it is **not an accuracy threshold**.

This small purposive corpus is not representative tenant traffic. Its translated examples are correlated, labels have a single curator, ambiguous intents are contestable, and one temperature-zero run does not establish reproducibility or load performance. Samples are grouped by intent: an early transport failure can leave later categories unsent, so inspect coverage rather than only averages. Agree quality criteria before inference. Publish only reviewed, privacy-safe aggregate findings with those limitations; never publish the raw private report or substitute fixture scores for model-quality evidence. Both synthetic generator paths have SQL report regressions, but their deterministic categories are not model predictions and do not recategorise historical tenant prompts.

### Governance boundaries that remain operator responsibilities

The product's saved opt-in is not a legal/privacy approval ledger: record the organisation's approval and processing boundary out of band. It does not enforce deployment geography or record approval actor/time. The import cap is per cycle, not daily, tenant-wide, distributed or monetary; explicit administrator test submissions bypass import counters and that cap. The evaluator's approval envelope does not change production spending controls. Minimum-person suppression is not differential privacy or protection against every overlapping-cohort inference.

## Reports, health and retained data

**Reports → Copilot** shows category mix and weekly trend for the selected immutable version. The portal's global report scope is applied on the server. Every category mix and weekly group needs **at least ten distinct people**; smaller groups are omitted, never zeroed. No department or per-person category breakdown is offered. Suppressed groups, failed enrichments and capped coverage mean displayed counts must not be presented as tenant-wide totals.

The **Copilot tab is available when the interaction-history import is enabled even if the Copilot audit import is off**. In that history-only configuration it does not load the audit or agent-chart reports. This only makes the existing aggregate report reachable: it does not enable history import, categorisation or raw-prompt processing consent. Classification still needs the separate durable opt-in and backend described above. If both history and audit imports are off, the tab is absent.

**Health → Prompt categories** and the administration editor show the latest ten import runs: documents sent/classified, Other, Not classified, capped/failed documents, reported input/output tokens and a translated operational reason. No prompt, model output, exception message, key or endpoint is included in those counter records.

The additive SQL tables are:

* `copilot_prompt_taxonomies`: immutable taxonomy version and administrator category definitions, not prompt content.
* `copilot_prompt_classifications`: one fact per interaction, stable category id, version and nullable administrator human-mode annotation.

Operational run counters live separately in the `PromptCategories` partition of `AnalyticsState` Azure Table storage, in a bounded `runs` entity containing the newest ten cycles. They are not joined to SQL or deleted with import logs. Counter writes fail open so a Table-storage outage does not fail an otherwise successful import; without durable storage, importer counters are process-local and the portal does not offer durable run history.

The operator-run retention script deletes classification facts before their interactions, with a cascading FK as a second guard. User-scope purge explicitly deletes the classification facts before interactions. Enabling categorisation does not schedule retention automatically. Taxonomies contain only administrator configuration; they are not individual usage records and remain available to interpret historical versions. Immutable SQL/Table taxonomy history has no automatic expiry or dedicated erase UI; do not remove shared definitions as part of a user's purge.

The migration creates **empty tables only**. No large table is rewritten or indexed, so upgrade time is expected to be seconds at 1M, 10M or 100M existing interaction rows, with short metadata locks rather than an online/offline index build. Fresh installations get these tables through the migration chain: the legacy `Create DB.sql` does not define their parent interaction-history tables either.
