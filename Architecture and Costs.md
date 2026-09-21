# Architecture & costs

The solution uses various components in Azure to operate, but not every component is required for every workload. For the data it can collect, see [What data is collected](Data%20Collection).

**For a small, short-lived, all-Azure proof of concept, budget approximately €55-60/month before tax**, using one Windows B1 App Service plan, a Basic SQL database and low-volume Application Insights, without Redis, Automation, AI Language or Service Bus. **This assumes telemetry fits within the unused shared Azure Monitor free ingestion allowance.** It is a **manual, reduced-footprint installation**, not the default installer bill. The assumptions, limitations and cost breakdown are below.

## Azure components

| Element | Role and whether it is needed | Starting tier / cost model |
|---|---|---|
| Azure App Service (Windows) + App Service plan | **Required for the Azure-hosted deployment.** Hosts the importer WebJobs and the administration/notification website on the **same plan**, not a separate plan per WebJob. | **B1 for a small PoC**; **B2 or higher for production**, starting with at least 3.5 GB RAM. Enable **Always On**. [Windows pricing](https://azure.microsoft.com/en-us/pricing/details/app-service/windows/). |
| Azure SQL logical server | Endpoint and administration boundary for the database; not a separate SQL Server VM. | No separate compute charge for the logical server; the database is billed. |
| Azure SQL Database | **Required.** Single source of reporting data; usually the main resource to scale as the dataset grows. | **Basic (5 DTUs, 2 GB maximum)** for a tiny PoC; **S0 (10 DTUs, 250 GB)** gives more room. The installer's production starting point is **S2 (50 DTUs)**; larger datasets and enhanced usage profiling can need more. [SQL pricing](https://azure.microsoft.com/en-us/pricing/details/azure-sql-database/single/). |
| Storage account | **Required.** Used by the WebJobs and for blob/table storage, including logs and optional PowerShell SQL extensions. | Standard, locally redundant storage (**LRS**) for a PoC. Capacity and transactions are metered even without detailed logging; usually a small cost at low volume. [Storage pricing](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/). |
| Key Vault | **Required by the standard deployment.** Holds the runtime credential used to access Microsoft 365. | **Standard**. Secret operations are usage-priced, **not inherently free**; approximately **€0.0258 per 10,000 operations** under the pricing assumptions below. [Key Vault pricing](https://azure.microsoft.com/en-us/pricing/details/key-vault/). |
| Application Insights + Log Analytics workspace | Used for solution diagnostics and **required for SharePoint web-traffic tracking**. Include these in the PoC, but keep telemetry volume low. | Pay-as-you-go ingestion and retention; a small PoC may fit within the available free ingestion allowance. Extra diagnostics and web tracking can increase this bill. [Azure Monitor pricing](https://azure.microsoft.com/en-us/pricing/details/monitor/). |
| Redis | **Optional for core imports and reporting.** Provides shared caches, delta tokens and import last-run state. **Teams deep analytics needs Redis** for its delegated token store. | Omit for the minimum PoC. New installer deployments use **Azure Managed Redis**; existing classic Azure Cache for Redis instances can be reused. Do not assume an old C0 price applies to a new Managed Redis deployment. [Redis pricing](https://azure.microsoft.com/en-us/pricing/details/managed-redis/). |
| Automation Account | **Optional.** Runs the enhanced usage-profile aggregation and scheduled SQL maintenance described in [Activity & Usage Analytics](Analytics). The ordinary imports run in WebJobs, not in Automation. | No standing charge for an idle account. The first **500 job-runtime minutes per subscription per month** are free; additional runtime is metered. The SQL work performed by runbooks still consumes database capacity. [Automation pricing](https://azure.microsoft.com/en-us/pricing/details/automation/). |
| Azure AI Language / Cognitive Services | **Optional.** Language, keyword and sentiment detection. | Omit unless testing those features; usage-priced when enabled. [Language pricing](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/language-service/). |
| Service Bus | **Optional; required only for Teams Calls imports.** Queues call notifications asynchronously using Entra ID RBAC. | Omit with `Calls=False`. Basic is sufficient for the public-endpoint scenario; private endpoints require Premium. [Service Bus pricing](https://azure.microsoft.com/en-us/pricing/details/service-bus/). |

### What "optional" means

The runtime's [connection-string configuration](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/main/src/AnalyticsEngine/Common/Entities/Config/AppConnectionStrings.cs) accepts a missing `Redis` connection string. Core importers use in-process alternatives where needed. Without Redis, cached delta tokens and import pacing/completion state do not survive process restarts, so some work may be repeated. The reporting data remains in SQL. Teams deep analytics and its Redis-backed token flow are not part of this no-Redis PoC.

Automation is not needed simply to collect Microsoft 365 usage reports. Leave the enhanced aggregation/maintenance runbooks unscheduled, or omit the account when installing manually, if those additional reports are not being evaluated.

> **Installer caveat:** Runtime optionality is not the same as an installer opt-out. The current [installer](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/main/src/AnalyticsEngine/App.ControlPanel.Engine/InstallerTasks/AzurePaaSInstallJob.cs) still provisions Redis, and provisions Automation when `GraphUsageReports` is selected; its configuration validation still asks for both resource names. The minimum estimate below therefore assumes a [manual installation](Installation-%E2%80%93-Manual-Setup) without Redis. For an installer-led deployment, add the price of the Redis resource it creates and review the actual resource list. A later installer run can provision its configured resources again.

## Estimated running costs

### Pricing assumptions

Prices checked **21 September 2026**, in **euros**, for **West Europe**, pay-as-you-go consumption, **730 hours/month**, one App Service instance and one database. They exclude VAT/taxes, negotiated discounts, reservations, free-trial credits, Microsoft 365/Copilot and Power BI licences, and implementation/support labour.

The estimate uses public PaaS endpoints with the required authentication, TLS and network access controls. Private endpoints, private DNS, a Hybrid Runbook Worker VM, extra security products, paid alerts, additional backup/retention and chargeable data transfer are **not included**. Check existing **subscription-level Microsoft Defender for Cloud plans and diagnostic policies**: they can automatically apply to new resources and add charges without any installer opt-in. If organisational policy requires these, price them separately rather than weakening the policy to match this estimate.

Rates come from the [Azure Retail Prices API](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices), using `currencyCode=EUR`, `armRegionName=westeurope` and consumption meters. Non-USD API prices are reference estimates, not a contractual quote. Recheck the [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) for the customer's region and agreement. SQL meters quoted per day are converted using `730 / 24` days; totals use unrounded rates.

### Minimum small PoC

This is a **low-volume functional evaluation**, not a production or performance benchmark. Use a small test tenant/dataset, enable only the imports being evaluated, and monitor database size and importer resource use.

| Component | PoC configuration / calculation | Estimated monthly cost |
|---|---|---:|
| Windows App Service plan | One **B1**, `€0.0644/hour x 730` | **€47.01** |
| Azure SQL Database | **Basic**, 5 DTUs, maximum 2 GB; `€0.1382/day x (730 / 24)` | **€4.20** |
| SQL logical server | No separate compute charge | **€0** |
| **Fixed hosting + database subtotal** | Before the usage-based services below | **€51.22** |
| Storage + Key Vault | Small capacity/transaction/secret-operation allowance, not a fixed tariff | Allow **€1-5** |
| Application Insights / Log Analytics | **€0 only if** ingestion fits within the unused free allowance and retention stays within the included period | **€0**, otherwise extra |
| Redis, Automation, AI Language and Service Bus | Not provisioned for this minimum scenario | **€0** |

**Practical budget: approximately €55-60/month before tax.** This rounds up the fixed subtotal and small usage allowance; it is **not a spending cap**. The Azure Monitor pay-as-you-go free ingestion allowance is **5 GB/month per billing account**, shared with other workloads, not a fresh allowance for every Application Insights resource. If that allowance is already used, Analytics Logs ingestion is approximately **€2.5674/GB** at the rates checked here. For example, 5 GB of additional billable ingestion adds about **€12.84**.

For a **seven-day test**, the B1 + Basic SQL portion is approximately **€11.79**, plus storage, Key Vault, any billable telemetry and other usage. There is no need to budget a whole month of these provisioned compute charges if the dedicated PoC resources are removed after the test.

**A little more room:** SQL **S0** costs approximately **€12.64/month**, bringing B1 + S0 to **€59.65/month before usage charges**; a small PoC budget of **€65-70/month** is more comfortable. S0 provides 10 DTUs and up to 250 GB, versus Basic's hard 2 GB limit. Neither is a promise of sufficient performance for a large tenant.

### Keeping the PoC within that budget

1. Use **Windows B1 with Always On**, not the cheaper Linux B1 rate. This solution uses ASP.NET/.NET Framework 4.8. Free/Shared App Service plans do not provide Always On and are not a reliable substitute for continuous imports; see [WebJobs requirements](https://learn.microsoft.com/en-us/azure/app-service/webjobs-create#continuous-vs-triggered-webjobs).
2. Follow the [manual installation](Installation-%E2%80%93-Manual-Setup), skipping Redis and other unneeded optional resources. Omit or clear the effective named **`Redis` connection string** for the website and WebJobs; do not leave a sample/placeholder endpoint configured or simply delete a cache that clients still reference. Keep the required SQL, Storage and credential configuration.
3. Leave **Teams Calls**, **Teams deep analytics**, **Cognitive Services** and **enhanced usage-profile aggregation** off unless they are the feature being tested. `Calls=False` avoids the Service Bus dependency. Disable SharePoint web tracking (`WebTraffic=False`) if it is outside the evaluation; Application Insights can still collect solution diagnostics.
4. Start with **`ImportAggressiveness=Gentle`**, following the [configuration reference](Configuration%20Reference#reducing-importer-cpu-usage-aggressiveness). This reduces concurrent work, not the Azure hourly price, and imports take longer. Monitor for throttling, timeouts and memory pressure; scale up when needed. Basic SQL's **2 GB** includes the database's data and indexes, so it is only suitable for a small dataset and short retention. [SQL tier limits](https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-dtu-single-databases).
5. Use low-volume telemetry and included retention, check **Cost Management**, and set a budget alert. Alerts are **not a hard cap**. A telemetry daily cap can discard events, including SharePoint tracking data, so do not treat it as a lossless cost control.
6. At the end, export any data needed and remove only the dedicated PoC resources. **Stopping the website or WebJobs does not stop App Service plan billing**, and provisioned Basic/S0 SQL databases do not auto-pause.

Existing appropriately sized Windows hosting, SQL capacity or Azure credits can reduce the **incremental** cost further, but they are not assumed in the figures above. Hosting outside Azure requires manual deployment/operations and is not the same as a fresh, installer-managed Azure deployment.

### Production sizing example

At the same rates, a **Windows B2** plan is approximately **€94.02/month** and **SQL S2 (50 DTUs)** is approximately **€63.21/month**: **€157.23/month before usage-based and optional services**. Around **€160-170/month** is therefore a starting budget only where telemetry/storage usage remains low and Redis and other optional services are omitted. An installer-created Redis resource increases this.

The previous medium-environment illustration was up to **20,000 users**, **1,000 teams**, around **10,000 hits/audit events daily**, and **one year of collected data**. Those are illustrative workload assumptions, **not a capacity guarantee**. Import choices, event volume, retention and concurrent reporting matter more than user count alone; enhanced usage profiling and larger workloads can require substantially higher SQL tiers. See [Activity & Usage Analytics](Analytics#how-much-extra-resources-are-needed).

## Architecture diagram

The diagram shows the broader architecture, including optional components; it is not the minimum PoC shopping list.

![Architecture diagram](media/architecture.jpg)
