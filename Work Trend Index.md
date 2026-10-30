## Guide topics

This entrypoint links to focused guides; detailed procedures, limitations and reference material are retained in the pages below.

- [WTI Evidence and Setup](WTI%20Evidence%20and%20Setup)
- [WTI Habit and Engagement](WTI%20Habit%20and%20Engagement)
- [WTI Agents and Leadership](WTI%20Agents%20and%20Leadership)
- [WTI Prompts and Governance](WTI%20Prompts%20and%20Governance)
- [WTI Outcomes and Comparisons](WTI%20Outcomes%20and%20Comparisons)

---

Use **Microsoft 365 Advanced Analytics** to investigate the questions raised by Microsoft's **2026 Work Trend Index**: is Copilot becoming a habit, are agents spreading into useful workflows, are managers participating, and what should an enablement programme do next?

This page connects those questions to the portal's actual measurements and explains how the solution produces them. It is an operator guide, **not a tenant edition of Microsoft's report, a readiness index, or a productivity score**. You do not need to read the source code to use it.

> **Release status: written for Stable 1854; [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856) is now the published Latest.** 1854 retained the 1850/1852 capabilities below and added [33 governed settings](Copilot%20Adoption%20Settings), [per-person licence diagnostics](User%20Licence%20Diagnostics) and importer/agent/backfill fixes, with no new EF migrations from 1852 and installer JSON **3.3 → 3.4.0**. 1856 adds four EF migrations and installer JSON **3.5.0**. Customer ZIPs remain .NET Framework 4.8. Follow [Updating the solution](Updating%20the%20solution); publishing a guide does not install features.

| Available in 1850 | Added in Stable 1852 |
|---|---|
| Core frequency/depth/breadth scoring, adoption bands, licensed/unlicensed analysis, licence opportunities, observed Cowork interactions, the three separate time-saved models and historical-range exports | Configurable score weights/band thresholds; manager modelling; leadership comparison; verified agent Origin/Kind and counted-turn improvements; agent breadth/depth/builders/reach and settled growth; Microsoft's tenant prompt line; optional prompt categories and Agent 365 catalog; recursive Snapshot facts and the comparison script |

For ordinary navigation and screenshots, use the [Copilot Adoption User Guide](Copilot%20Adoption%20User%20Guide). For the full metric contracts, use [Copilot Adoption Tool](Copilot%20Adoption%20Tool). This page explains their relationship to the research.

### Contents

- [From Microsoft's research to your tenant](#from-microsofts-research-to-your-tenant)
- [Choose the question before the chart](#choose-the-question-before-the-chart)
- [Prepare the evidence and permissions](WTI%20Evidence%20and%20Setup#prepare-the-evidence-and-permissions)
- [How the solution works](WTI%20Evidence%20and%20Setup#how-the-solution-works)
- [Is use becoming a habit?](WTI%20Habit%20and%20Engagement#is-use-becoming-a-habit)
- [Are agents becoming part of work?](WTI%20Agents%20and%20Leadership#are-agents-becoming-part-of-work)
- [Are managers and leaders participating?](WTI%20Agents%20and%20Leadership#are-managers-and-leaders-participating)
- [What work are people asking AI to do?](WTI%20Prompts%20and%20Governance#what-work-are-people-asking-ai-to-do)
- [What governance signals accompany that use?](WTI%20Prompts%20and%20Governance#what-governance-signals-accompany-that-use)
- [How does Microsoft's own tenant prompt figure fit?](WTI%20Prompts%20and%20Governance#how-does-microsofts-own-tenant-prompt-figure-fit)
- [What can we say about time and productivity?](WTI%20Outcomes%20and%20Comparisons#what-can-we-say-about-time-and-productivity)
- [Make the comparison repeatable](WTI%20Outcomes%20and%20Comparisons#make-the-comparison-repeatable)
- [When a figure is blank](WTI%20Outcomes%20and%20Comparisons#when-a-figure-is-blank)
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
| Are agents spreading, or concentrated in a few teams? | **Analyst view** department agent columns and **Agents** reach/growth (1852) | Distinguish reach from repeated use; find workflows worth enabling elsewhere | Every agent exists in the usage inventory, or raw audit rows equal turns |
| Are people building reusable workflows? | **Agent builders** beside department agent use (1852) | Identify departments with create/publish/share activity and discuss enablement support | The counted builder owns a particular usage or billing agent |
| Are managers and leaders modelling use? | Manager comparison and **Leadership group compared with the tenant** (1852) | Compare like-for-like licensed/unlicensed manager groups; discuss support with teams | Manager use caused adoption, or the result measures employees' perceptions of support |
| What kinds of work are people asking AI to do? | Optional **Reports → Copilot → Prompt categories** (1852) | Review the reported sample's goals, taxonomy version and failed/capped classifications | The mix reproduces Microsoft's work-activity percentages or measures actual delegation |
| What safety and grounding evidence accompanies use? | **Insights → DLP impact**, including governance signals (1852) | Review reported flags, label/resource use and policy matches through approved governance processes | A rate is a security-effectiveness rating, or an event proves protected content leaked |
| Did an enablement intervention coincide with change? | **Excel report**, matched settings/periods/scopes and an approved external survey | Keep a baseline, compare comparable facts, and investigate changed usage and experience together | A before/after increase proves causality, profit or better work |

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
| [#683](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/683) / [#684](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/684) — tuning | **1854 ships 33 governed fields; #683 is completed.** Activation-window reporting remains open under #684; history windows and row/performance caps remain fixed, not tenant-editable |

Use the report as a set of research questions and guidance. Do not claim a survey replica, a 15× tenant target or a match to publisher-global percentages.

## Sources and implementation evidence

**Official research and API contracts**, checked 11 October 2026:

- [2026 Work Trend Index report and methodology](https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization): global telemetry versus self-reported survey, agent definition, O*NET fractional sample and conceptual modes.
- [Graph Copilot user-count summary](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusercountsummary): permission, D28/D30 versions, prompt fields and available surfaces.
- [Purview Copilot audit schema](https://learn.microsoft.com/en-us/purview/audit-copilot): resource, agent, message, model and policy evidence.
- [Agent 365 package list](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/copilotpackages-list): catalogue licence, application permission and API scope.
- [Foundry data privacy](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy): processing boundaries, filtering and service-side data handling.
- [Microsoft Copilot assisted-hours methodology](https://learn.microsoft.com/en-us/viva/insights/org-team-insights/copilot-dashboard#details-on-the-copilot-assisted-hours-metric): context for a time-credit model, not measured tenant savings.

The line-pinned links below retain the **published 1852 baseline at `f539794c`** for those original metric contracts; they are not evidence of later changes. For **1854** deltas use the released [settings contract](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/1854/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionScoreSettings.cs), [agent inventory analysis](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/1854/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionService.cs), and [route definitions](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/1854/src/AnalyticsEngine/Web/Scripts/portal/src/navigation.tsx). These are released-source references, not live operational proof.

| Claim checked | Implementation evidence |
|---|---|
| Depth confidence, source fallback and activity bands | [Scoring](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionScoring.cs#L164-L222) |
| Scored-user denominator and no prompt/audit summation | [Summary calculations](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionService.cs#L1959-L2088) |
| Customer-built scope, active-user denominator and breadth/depth | [Agent calculations](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionService.cs#L2820-L2946) |
| Fixed settled growth, coverage and separate billed agents | [Growth windows](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionAgentGrowth.cs#L30-L215) and [billing SQL](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionSql.cs#L2120-L2146) |
| Leadership cohort/complement suppression | [Leadership comparison](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Common/Entities/LeadershipCohort/LeadershipAdoptionComparison.cs#L160-L248) |
| Prompt-only cap/opt-in and scoped, versioned ten-person groups | [Classifier](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/WebJob.Office365ActivityImporter.Engine/Graph/Copilot/InteractionHistory/PromptCategoryClassifier.cs#L27-L98) and [report SQL](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Common/Entities/PromptCategories/PromptCategoryReportSql.cs#L3-L23) |
| Reported-flag denominators and retained constituent/resource evidence | [Governance SQL](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Web/Controllers/DlpAPIController.cs#L794-L887) |
| Separate Cowork/licence forecast arithmetic | [Cowork model](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionScoring.cs#L1767-L1804) and [licence model](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionScoring.cs#L2073-L2158) |
| Recursive nullable facts, list counts and deliberate sheet exclusions | [Workbook facts](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/f539794c9689ae5681703fca5fa4580faa674465/src/AnalyticsEngine/Common/Entities/CopilotAdoption/CopilotAdoptionWorkbook.cs#L3302-L3450) |
