![Design Header](media/design.jpg)

**Own your Microsoft 365 usage data — and get far more insight than the admin center gives you.**

Microsoft 365 Advanced Analytics is an open-source engine that continuously collects *enhanced* usage data from across Microsoft 365 — SharePoint, Teams, Outlook, OneDrive, Viva Engage (Yammer), Copilot, Power Platform and more — into a **single SQL database you own**. Reporting and dashboards then build on that dataset, so you can analyse adoption, engagement and ROI in ways the built-in reports can't.

**Copilot is where this solution goes deepest**, and it is where most people start — see below.

## Copilot analytics

Microsoft's own Copilot reporting tells you how many people were "active". This solution tells you *who*, *in which apps and agents*, *against which files*, *at what cost* — and keeps the history for as long as you want it.

Read cost/value sources separately: audit credit estimates are **not a bill**, billed consumption needs its own import, and Copilot Adoption's time forecasts are **modelled hours, never currency or measured productivity**. Your retention policy determines which history remains available.

[![The Copilot Adoption overview in the portal](media/copilot-adoption-adoption-top.png)](Copilot%20Adoption%20User%20Guide)

<sub>The released Copilot Adoption Analyst view with local fictional fixtures. This illustrates the UI, not deployed-backend processing or persistence.</sub>

| Start here | What it gives you |
|-|-|
| **[Copilot analytics](Copilot)** | The data itself: every interaction with its app host, agent (including custom agents), accessed resources, AI models, response messages and estimated Copilot Credits — plus optional [prompt-history statistics](Copilot%20Reports%20and%20Prompt%20History#copilot-ai-interaction-history-prompt-history) (never the prompt text), [Microsoft's own usage reports](Copilot%20Reports%20and%20Prompt%20History#copilot-usage-reports) and [DLP impact](Copilot%20DLP%20and%20Governance#dlp-impact-on-copilot). |
| **[Copilot Adoption Tool](Copilot%20Adoption%20Tool)** | The portal area that answers the two spending questions: who is paying for a licence they don't use, and who would benefit from one they don't have. Grades engagement 0–100, counts *unlicensed* Copilot Chat use as proven demand, and exports the lot with department, manager and job title. |
| **[Copilot Adoption – User Guide](Copilot%20Adoption%20User%20Guide)** | How to actually run a licence-reclaim review, plan an enablement programme, and prove it worked. |
| **[Agent costs](Agent%20Costs)** | What your **Copilot Studio agents** cost in Copilot Credits, and what agent workloads cost in **Azure** — per agent, per day, and (where Microsoft reports it) per person. |
| **[Agent 365 package catalog](Agent%20365%20Package%20Catalog)** | Optional inventory/aggregate metrics shipped in 1852, including explicit Never used versus Usage not reported; not billed usage. |
| **[Prompt categories](Prompt%20Categories)** | Optional, governed prompt-only taxonomy enrichment shipped in 1852; durable administrator opt-in, bounded model calls and no O*NET/accuracy claim. |

> **Latest stable: [1854](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1854).** Adds the [33-field governed adoption editor](Copilot%20Adoption%20Settings), [per-person licence diagnostics and refresh](User%20Licence%20Diagnostics), [installer health monitoring](Installer-health-monitoring), and importer/backfill/recovery fixes. Customer ZIPs remain **.NET Framework 4.8**. There are **no new EF migrations from 1852**; saved installer JSON advances **3.3 → 3.4.0**. Read [Updating the solution](Updating%20the%20solution); optional historical repair is not a migration.

> **Copilot adoption reporting direction:** the **Copilot Adoption portal replaces the requested Power BI adoption version** (#261); that adoption-specific PBI version is deprecated. This does **not** deprecate unrelated Activity & Usage Analytics, SharePoint or other supported PBIT reports.

> **Permissions and timing.** Copilot collection is switched on with the **`Copilot`** flag in `ImportJobSettings` (off by default), which subscribes the importer to the `Audit.General` audit feed. It needs **no extra Entra consent** — it rides the same `ActivityFeed.Read` grant as the standard activity import, and so does [DLP impact](Copilot%20DLP%20and%20Governance#dlp-impact-on-copilot). Expect a **2–3 day delay** between an interaction and its audit event appearing. The other optional Copilot feeds — [usage reports](Copilot%20Reports%20and%20Prompt%20History#copilot-usage-reports), [prompt history](Copilot%20Reports%20and%20Prompt%20History#copilot-ai-interaction-history-prompt-history) and [agent costs](Agent%20Costs) — each need their own grant, and meeting enrichment additionally needs a [Teams application access policy](Copilot#meeting-enrichment-also-needs-a-teams-application-access-policy). Full list: [required permissions](Copilot#required-permissions).

## Why it's more than the built-in reports

| | Microsoft 365 built-in reports | Microsoft 365 Advanced Analytics |
|-|-|-|
| **History** | Rolling 7–180 days | Keep as long as you want — *you* control retention |
| **Data access** | Locked in the admin center, limited export | One SQL database in **your** tenant — query it any way |
| **Scope** | Siloed per workload, pre-aggregated | Unified, joinable schema across every workload |
| **Granularity** | High-level counts | Page hits/clicks/sessions, per-call quality, per-email + sentiment, Copilot interactions, files & resources |
| **People** | Names often de-identified | Identifiable users enriched with department, manager, job title, office and license/SKU |
| **Reporting** | Microsoft's fixed report set | Your own Power BI & dashboards (templates included) |
| **Enrichment** | — | Optional AI sentiment, language & keyword detection |

## What you can do with it

- **Track Copilot adoption & ROI** — who's using it, in which apps and agents, against which files and resources, and what the agents cost.
- **Measure real adoption** by department, region, role or license — not just tenant-wide totals.
- **See how SharePoint is actually used** — page hits, sessions, link clicks, searches, performance, geography and device, down to the page.
- **Right-size licensing** with per-user, per-app usage history.
- **Watch Teams call quality** and meeting habits at the session level.
- **Trend over years**, not weeks, with history you keep.

> **Tip:** the engine covers many workloads, and **you may not need them all**. Decide which areas of data collection you need first — that keeps the required permissions and prerequisites to a minimum. The full list is in [What data is collected](Data%20Collection).

## Start here

1. **[Prerequisites](Prerequisites)** — the service principals, permissions (Graph/Microsoft 365 API + Azure RBAC), and tenant/subscription configuration you need.
2. **[Install with the installer](Deployment%20Guidance)** — the standard, installer-driven deployment. (Prefer to do it by hand? See [Manual installation](Installation-%E2%80%93-Manual-Setup).)
3. **[Verify the deployment](Verify)** — confirm the import jobs are running.

Optional during install: [private endpoints](Private%20Endpoints) and [certificate authentication](Certificate%20Authentication).

## Understand the solution

* **[What data is collected](Data%20Collection)** — the full data-collection map across SharePoint, Teams, Outlook, OneDrive, Viva Engage (Yammer), Copilot, Power Platform and more.
* **[Architecture & costs](Architecture%20and%20Costs)** — the Azure components used, performance tiers, and indicative running costs.
* **[Database schema](Database%20Schema)** — the SQL tables the data lands in.

## Solutions built on the engine

Some of these require additional configuration after the engine is installed (see [Additional solutions](Deployment%20Guidance#additional-solutions)).

* **[Copilot](Copilot)** — Copilot usage, adoption and agent-cost reporting. See [Copilot analytics](#copilot-analytics) above.
* **[Activity & Usage Analytics](Analytics)** — Power BI reporting over the collected dataset (see also the [data model](Analytics%20-%20Data%20model)).
* **SharePoint Insights** — an additional solution built on the engine (see the repository).

## Operate & maintain

* [Updating the solution](Updating%20the%20solution)
* [Monitoring](Monitoring), [health alerts](Health%20Alerts) and [system performance](Monitoring%20System%20Performance)
* [Troubleshooting](Troubleshooting) and [known issues](Known%20Issues)

## Related projects in this repository

* [Telemetry Service](Telemetry%20Service) — a private, MSAL-protected dashboard (source under `src/TelemetryService/`) that receives anonymous, opt-in usage telemetry from deployed analytics engines so the project team can see which versions, solutions and workloads are in active use. No tenant data is ever sent. Work in progress.

> Use the **sidebar** for the full list of pages, grouped by topic.
