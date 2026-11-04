[Work Trend Index](Work%20Trend%20Index) → **WTI Evidence and Setup**

## Prepare the evidence and permissions

Check **Administration → Service configuration / Service health** before interpreting empty or low figures. That check needs **Administration**; ordinary aggregate report reading does not.

### Which feeds enable which answers

These are independent imports. Enabling one does not supply the others.

| Feed or setting | Enables | Required access and operational checks |
|---|---|---|
| **User metadata**: Graph directory, organisational SKUs and licence assignments | Seat classification and denominators; department/manager attributes; licence history after completed refreshes | Runtime Graph application grant `User.Read.All`, plus `Organization.Read.All` for purchased and unassigned seats (they show as Unknown without it), and the documented group grants for import scoping. Test Configuration checks `User.Read.All`, `Directory.Read.All` and `Organization.Read.All`; see [Copilot Adoption permissions](Copilot%20Adoption%20permissions). Confirm the user/licence refresh succeeded |
| **Copilot interactions**: `Copilot` import from the Office 365 Management Activity API | Audit-sourced engagement, unlicensed Chat use, app/agent usage, Cowork interactions, resource/embedded-DLP evidence and growth history | Admin-consented `ActivityFeed.Read`, tenant auditing and sufficient retained history. The live feed normally arrives about 2–3 days late |
| **Power Platform activity**: `ImportPowerPlatform`, including Copilot Studio authoring | Builder counts (1852) | `ActivityFeed.Read` plus auditing enabled in the relevant Power Platform environments. Creation/publishing/sharing is not the Copilot interaction feed |
| **Microsoft Copilot usage reports**: `GraphCopilotUsageReports` | Licensed-user fallback evidence and the official tenant prompt line (1852) | Admin-consented Graph application `Reports.Read.All`; global Microsoft cloud. Confirm report date, version and concealment status |
| **Microsoft 365 usage reports**: Teams, Outlook, SharePoint and OneDrive | Licence opportunity and Cowork workload/readiness forecasts | The installer's **Usage reports** workload, with `Reports.Read.All`, workload reports enabled and their dated snapshots available. These are report-derived workloads, not Copilot task counts |
| Optional **Copilot AI interaction history** plus separate **Prompt categories** opt-in | Prompt statistics and, in 1852, sampled goal-category facts | Explicit application `AiEnterpriseInteraction.Read.All` consent, the user's `M365_COPILOT_BUSINESS_CHAT` service plan, pilot/user rotation and cap; a compatible model and durable administrator opt-in for categories |
| Optional **Copilot Studio credits** | Capacity snapshot and separate billed-agent consumption evidence (1852) | Capacity: Power Platform Reader for the runtime enterprise application. Consumption in 1852: delegated billing permissions and a connected authorised administrator, with durable credential storage |
| Optional **Agent 365 package catalog** | Catalog of packages that exist and usage metrics Microsoft supplies (1852) | Tenant Agent 365 licence, application `CopilotPackages.Read.All` with consent, global cloud, explicit off-default import toggle |
| Optional **DLP.All**: `ImportDlp` | The separate tenant-wide DLP view for other workloads | Explicit `ActivityFeed.ReadDlp` consent. **Not needed for Copilot-embedded DLP or its governance signals; never combine the feeds** |

Use [Prerequisites](Prerequisites), [Configuration Reference](Configuration%20Reference#what-to-import--importjobsettings), [App Registrations Setup](App%20Registrations%20Setup), [Agent Costs Setup](Agent%20Costs%20Setup) and [Prompt Categories](Prompt%20Categories) for setup. This page does not replace their consent or networking instructions.

### Reading access is not administrative access

- **Aggregates:** available to signed-in readers, subject to server-enforced report scope, source availability and privacy suppression. The Agent 365 catalog is an **Administration** report.
- **Administration** (`Portal.Administration`): configuration, health, score settings, leadership-group setup, prompt opt-in and billing connection. Installing the solution or holding this role does **not** grant See PII.
- **See PII** (`Portal.SeePII`): authorised named-user lists, applicable rankings, people filters and person-level exports. Past ranges hide named action lists even from these readers.
- **Global report-filter bypass in 1852 requires both roles.** Neither role overrides small-group suppression.

See [Portal Permissions](Portal%20Permissions) and [Report Filter](Report%20Filter). Keep portal-role enforcement enabled; do not use an enforcement bypass to make a small cohort reportable.

<a id="upgrade-before-enabling-upcoming-feeds"></a>
### Upgrade before enabling 1852 feeds

The current customer release, **1857**, remains **Windows / .NET Framework 4.8**, with saved installer configuration **3.5.0** as in 1856 (1854 wrote 3.4.0 and 1852 wrote 3.3.0). No release since 1846 uses Redis. 1854 added no EF migration from 1852; 1856 added four of its own ([upgrade guide](Upgrade%20to%20the%20Next%20Release)); 1857 added none. The chain below is for installations that have not yet applied the **1852** schema, not a new requirement of later releases.

After `202610021200001_LicenceHistory`, apply these **three purely additive migrations in order**:

1. `202610071200001_Agent365PackageCatalog`
2. `202610071400001_CopilotTurnPairing`
3. `202610080900001_AddPromptCategories`

They add empty tables/own indexes and a nullable conversation-id column, not a rewrite/backfill of existing facts. Brief schema locks can still wait on active work. Use matching release binaries and migrations, pause importers during the maintenance window, and follow [Updating the solution → Exact migration and manual-script order](Upgrade%20to%20Build%201852#exact-migration-and-manual-script-order). All three matching manual SQL assets are attached to [Stable 1852](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1852).

**A model provisioned by the installer is not prompt-processing consent.** Agent 365 import, model provisioning and the durable category opt-in are separate decisions.

## How the solution works

The portal is not querying Microsoft services afresh every time someone opens an adoption chart. It reads evidence already imported into the solution.

1. **Collect independent sources.** The activity importer reads Management Activity audit records and the enabled Graph directory/licence/usage-report feeds. Optional history, package and billing imports have their own permissions, cadence and checkpoints. The installer and runtime use separate Entra app registrations; runtime Azure access is RBAC-first, with the documented resource grants.
2. **Persist facts, not a ready-made WTI answer.** Azure SQL holds Copilot interactions and their resource/message/model/plugin metadata, directory/licence/report facts, authoring events and optional category/catalog/billing facts. Audit metadata is not prompt text. Interaction-history statistics and category enrichment are separate from audit records.
3. **Keep operational state separate.** The `AnalyticsState` Azure Table holds configuration, import/delta checkpoints and optional opt-ins, taxonomy versions, leadership membership/request state and protected delegated credentials. Some per-user interaction-history watermarks are SQL facts. No Redis is required.
4. **Analyse a defined period and population.** Server-side SQL aggregates the retained facts; the analysis applies the shared score and cohort rules. The web app shares an in-flight analysis and caches completed analyses in-process for about ten minutes, keyed by period, seat classification and effective customised score settings. A narrowed view is derived from that analysis with server-enforced scope; explicitly tenant-wide sections remain labelled.
5. **Return the working with the answer.** The typed API sends facts, source/coverage warnings and options to the multilingual SPA. English and Spanish product labels/help are live; imported names and administrator-authored data are not translated. The workbook is another presentation of the same analysis, not a separately computed answer.

**Score-settings safeguard in 1852:** each report/export request rereads the effective settings before joining or reusing cached analysis. Unreadable configured Table storage causes a fail-closed report error (**HTTP 503**, `copilotAdoptionSettingsUnavailable`), not substitution of defaults or a stale cached score. Storage opening/read/save has a **ten-second deadline**. A page already open keeps its calculated settings until refreshed. If a save times out, reload current settings/history before retrying: the write may have completed.

This architecture explains why **healthy imports, retained history and known settings come before interpreting a chart**. A cached analysis is neither live telemetry nor a permanently frozen historical baseline.

---

[Return to Work Trend Index](Work%20Trend%20Index) · [All topics in this guide](Work%20Trend%20Index#guide-topics)

[Next: WTI Habit and Engagement](WTI%20Habit%20and%20Engagement)
