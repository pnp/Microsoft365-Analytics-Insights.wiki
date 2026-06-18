![Design Header](media/design.jpg)

Welcome to the **Microsoft 365 Advanced Analytics** project home.

This is an analytics engine that extracts much more analytics from Microsoft 365 than is available out of the box. At its core is an ingestion engine that collects enhanced Microsoft 365 usage data and stores it in a single SQL Server database. Other solutions then use that dataset to offer enhanced functionality or reporting.

> **Tip:** the engine covers many workloads, and **you may not need them all**. Decide which areas of data collection you need first — that keeps the required permissions and prerequisites to a minimum. The full list is in [What data is collected](Data%20Collection).

## Start here

1. **[Prerequisites](Prerequisites)** — the service principals, permissions (Graph/Microsoft 365 API + Azure RBAC), and tenant/subscription configuration you need.
2. **[Install with the installer](Deployment%20Guidance)** — the standard, installer-driven deployment. (Prefer to do it by hand? See [Manual installation](Installation-%E2%80%93-Manual-Setup).)
3. **[Verify the deployment](Verify)** — confirm the import jobs are running.

Optional during install: [private endpoints](Private%20Endpoints) and [certificate authentication](Certificate%20Authentication).

## Understand the solution

* **[What data is collected](Data%20Collection)** — the full data-collection map across SharePoint, Teams, Outlook, OneDrive, Yammer, Copilot, Power Platform and more.
* **[Architecture & costs](Architecture%20and%20Costs)** — the Azure components used, performance tiers, and indicative running costs.
* **[Database schema](Database%20Schema)** — the SQL tables the data lands in.

## Solutions built on the engine

Some of these require additional configuration after the engine is installed (see [Additional solutions](Deployment%20Guidance#additional-solutions)).

* **[Activity & Usage Analytics](Analytics)** — Power BI reporting over the collected dataset (see also the [data model](Analytics%20-%20Data%20model)).
* **[Copilot Analytics](Copilot)** — Copilot usage and adoption reporting.
* **Adoptify** and **SharePoint Insights** — additional solutions built on the engine (see the repository).

## Operate & maintain

* [Updating the solution](Updating%20the%20solution)
* [Monitoring](Monitoring), [health alerts](Health%20Alerts) and [system performance](Monitoring%20System%20Performance)
* [Troubleshooting](Troubleshooting) and [known issues](Known%20Issues)

## Related projects in this repository

* [Telemetry Service](Telemetry%20Service) — a private, MSAL-protected dashboard (source under `src/TelemetryService/`) that receives anonymous, opt-in usage telemetry from deployed analytics engines so the project team can see which versions, solutions and workloads are in active use. No tenant data is ever sent. Work in progress.

> Use the **sidebar** for the full list of pages, grouped by topic.
