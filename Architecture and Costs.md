The solution uses various components in Azure to operate, but not every component is required for every workload. For the data it can collect, see [What data is collected](Data%20Collection).

**For a small, short-lived, all-Azure proof of concept, budget approximately €55-60/month before tax**, using one Windows B1 App Service plan, a Basic SQL database and low-volume Application Insights, without Automation, AI Language or Service Bus. **This assumes telemetry fits within the unused shared Azure Monitor free ingestion allowance.** It is a **reduced-footprint installation**; the standard installer no longer adds a cache service. The assumptions, limitations and cost breakdown are below.

## Azure components

Runtime state that used to require a cache now lives in the solution storage account, in an Azure Table named `AnalyticsState`. The table is created automatically on first use and is normally a few MB. It is covered by the storage account row below; no separate cache resource is provisioned.

| Element | Role and whether it is needed | Starting tier / cost model |
|---|---|---|
| Azure App Service (Windows) + App Service plan | **Required for the Azure-hosted deployment.** Hosts the importer WebJobs and the administration/notification website on the **same plan**, not a separate plan per WebJob. Since Stable 1856 ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)), each importer WebJob ships a `settings.job` file that makes it a singleton, so scaling the App Service out to more instances runs one copy of each importer, not one per instance; see [Scaling out the App Service](#scaling-out-the-app-service). | **B1 for a small PoC**; **B2 or higher for production**, starting with at least 3.5 GB RAM. Enable **Always On**. [Windows pricing](https://azure.microsoft.com/en-us/pricing/details/app-service/windows/). |
| Azure SQL logical server | Endpoint and administration boundary for the database; not a separate SQL Server VM. | No separate compute charge for the logical server; the database is billed. |
| Azure SQL Database | **Required.** Single source of reporting data; usually the main resource to scale as the dataset grows. | **Basic (5 DTUs, 2 GB maximum)** for a tiny PoC; **S0 (10 DTUs, 250 GB)** gives more room. The installer's production starting point is **S2 (50 DTUs)**; larger datasets and enhanced usage profiling can need more. [SQL pricing](https://azure.microsoft.com/en-us/pricing/details/azure-sql-database/single/). |
| Storage account | **Required.** Used by the WebJobs and for blob/table storage, including logs and optional PowerShell SQL extensions. | Standard, locally redundant storage (**LRS**) for a PoC. Capacity and transactions are metered even without detailed logging; usually a small cost at low volume. [Storage pricing](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/). |
| Key Vault | **Required by the standard deployment.** Holds the runtime credential used to access Microsoft 365. | **Standard**. Secret operations are usage-priced, **not inherently free**; approximately **€0.0258 per 10,000 operations** under the pricing assumptions below. [Key Vault pricing](https://azure.microsoft.com/en-us/pricing/details/key-vault/). |
| Application Insights + Log Analytics workspace | Used for solution diagnostics and **required for SharePoint web-traffic tracking**. Include these in the PoC, but keep telemetry volume low. | Pay-as-you-go ingestion and retention; a small PoC may fit within the available free ingestion allowance. Extra diagnostics and web tracking can increase this bill. [Azure Monitor pricing](https://azure.microsoft.com/en-us/pricing/details/monitor/). |
| Automation Account | **Optional.** Runs the enhanced usage-profile aggregation and scheduled SQL maintenance described in [Activity & Usage Analytics](Analytics). The ordinary imports run in WebJobs, not in Automation. | No standing charge for an idle account. The first **500 job-runtime minutes per subscription per month** are free; additional runtime is metered. The SQL work performed by runbooks still consumes database capacity. [Automation pricing](https://azure.microsoft.com/en-us/pricing/details/automation/). |
| Azure AI Language / Cognitive Services | **Optional.** Language, keyword and sentiment detection. | Omit unless testing those features; usage-priced when enabled. [Language pricing](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/language-service/). |
| Azure OpenAI prompt-categorisation deployment | **Optional; defaults off.** Existing compatible backend or separately opted-in installer provisioning. Durable portal processing opt-in is an independent step. | Token-priced usage, model/quota/processing-boundary dependent; not included in the minimum PoC budget. See [Prompt categories](Prompt%20Categories). |
| Service Bus | **Optional; required only for Teams Calls imports.** Queues call notifications asynchronously using Entra ID RBAC. | Omit with `Calls=False`. Basic is sufficient for the public-endpoint scenario; private endpoints require Premium. [Service Bus pricing](https://azure.microsoft.com/en-us/pricing/details/service-bus/). |

### What "optional" means

The required runtime state is kept in the existing `Storage` account, not in a separate cache. The `AnalyticsState` table holds import last-run stamps, Graph delta checkpoints, Teams authorisation tokens, sent-email mailbox cursors and short-lived Azure AI Language result cache entries. The installer always configures the `Storage` connection string. Without one (normally only a development setup), this state is kept in memory instead, just as it was when no Redis connection string was configured: it resets whenever the process restarts, and Teams deep analytics cannot be enabled.

Automation is not needed simply to collect Microsoft 365 usage reports. Leave the enhanced aggregation/maintenance runbooks unscheduled, or omit the account when installing manually, if those additional reports are not being evaluated.

### Scaling out the App Service

App Service starts a continuous WebJob on **every** instance of a scaled-out App Service unless the WebJob is marked as a singleton. Builds before Stable 1856 weren't, so scaling the plan out to two or more instances, by hand or with autoscale, ran each importer once per instance. The copies interfered with each other's saves through the fixed-name SQL staging tables the importers use, and duplicated usage-report rows. On those builds, keep the App Service at **one instance**, and scale **up** rather than out if the importers need more resources.

From Stable 1856 ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)), `Office365ActivityImporter` and `AppInsightsImporter` each ship a `settings.job` file containing `{"is_singleton": true}`, so App Service runs one copy of each, on one instance, however many instances the website has. The website itself still runs on every instance.

**Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #858](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/858)): Copilot Adoption keeps its loading progress and its **Retry failed analysis** state in the memory of the instance that runs the analysis, so keep **Session affinity** on while the website runs on more than one instance. See [Copilot Adoption troubleshooting → Loading progress and retrying a failed analysis](Copilot%20Adoption%20Troubleshooting#loading-progress-and-retrying-a-failed-analysis).

The singleton applies to one App Service. A **deployment slot**, or another App Service pointed at the same database, still runs importers of its own, so stop the WebJobs there. When App Service stops a WebJob, for example during a deployment, it can start the replacement before the old process has exited, so two copies can still overlap briefly.


## Estimated running costs

### Pricing assumptions

Prices checked **30 September 2026**, in **euros**, for **West Europe**, pay-as-you-go consumption, **730 hours/month**, one App Service instance and one database. They exclude VAT/taxes, negotiated discounts, reservations, free-trial credits, Microsoft 365/Copilot and Power BI licences, and implementation/support labour.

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
| Automation, AI Language and Service Bus | Not provisioned for this minimum scenario | **€0** |

**Practical budget: approximately €55-60/month before tax.** This rounds up the fixed subtotal and small usage allowance; it is **not a spending cap**. The Azure Monitor pay-as-you-go free ingestion allowance is **5 GB/month per billing account**, shared with other workloads, not a fresh allowance for every Application Insights resource. If that allowance is already used, Analytics Logs ingestion is approximately **€2.5674/GB** at the rates checked here. For example, 5 GB of additional billable ingestion adds about **€12.84**.

For a **seven-day test**, the B1 + Basic SQL portion is approximately **€11.79**, plus storage, Key Vault, any billable telemetry and other usage. There is no need to budget a whole month of these provisioned compute charges if the dedicated PoC resources are removed after the test.

**A little more room:** SQL **S0** costs approximately **€12.64/month**, bringing B1 + S0 to **€59.65/month before usage charges**; a small PoC budget of **€65-70/month** is more comfortable. S0 provides 10 DTUs and up to 250 GB, versus Basic's hard 2 GB limit. Neither is a promise of sufficient performance for a large tenant.

### Keeping the PoC within that budget

1. Use **Windows B1 with Always On**, not the cheaper Linux B1 rate. This solution uses ASP.NET/.NET Framework 4.8. Free/Shared App Service plans do not provide Always On and are not a reliable substitute for continuous imports; see [WebJobs requirements](https://learn.microsoft.com/en-us/azure/app-service/webjobs-create#continuous-vs-triggered-webjobs).
2. Use the installer and, in **Azure environment**, set **Starting performance** to **Testing**: new resources are created on a B1 App Service plan and a Basic SQL database. Untick the options a new configuration switches on by default, which this budget leaves out: **Enable cognitive analytics** (**Azure AI**), Service Bus **Enable (required for Teams calls)** (**Database & storage**) and, if you don't want them, **Enable Azure Monitor health alerts** (**Hosting & services**). Use the [manual installation](Installation-%E2%80%93-Manual-Setup) only if the installer can't be used. Either way, keep the required SQL, Storage and credential configuration; the state table uses the existing storage account.
3. Leave **Teams Calls**, **Teams deep analytics**, **Cognitive Services** and **enhanced usage-profile aggregation** off unless they are the feature being tested. `Calls=False` avoids the Service Bus dependency. Disable SharePoint web tracking (`WebTraffic=False`) if it is outside the evaluation; Application Insights can still collect solution diagnostics.
4. Start with **`ImportAggressiveness=Gentle`**, following the [configuration reference](Importer%20Tuning%20Reference#reducing-importer-cpu-usage-aggressiveness). This reduces concurrent work, not the Azure hourly price, and imports take longer. Monitor for throttling, timeouts and memory pressure; scale up when needed. Basic SQL's **2 GB** includes the database's data and indexes, so it is only suitable for a small dataset and short retention. [SQL tier limits](https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-dtu-single-databases).
5. Use low-volume telemetry and included retention, check **Cost Management**, and set a budget alert. Alerts are **not a hard cap**. A telemetry daily cap can discard events, including SharePoint tracking data, so do not treat it as a lossless cost control.
6. At the end, export any data needed and remove only the dedicated PoC resources. **Stopping the website or WebJobs does not stop App Service plan billing**, and provisioned Basic/S0 SQL databases do not auto-pause.

Existing appropriately sized Windows hosting, SQL capacity or Azure credits can reduce the **incremental** cost further, but they are not assumed in the figures above. Hosting outside Azure requires manual deployment/operations and is not the same as a fresh, installer-managed Azure deployment.

### Production sizing example

At the same rates, a **Windows B2** plan is approximately **€94.02/month** and **SQL S2 (50 DTUs)** is approximately **€63.21/month**: **€157.23/month before usage-based and optional services**. Around **€160-170/month** is therefore a starting budget only where telemetry/storage usage remains low and optional services are omitted. The removed cache line item previously added about **€23.80/month** for the installer default Azure Managed Redis Balanced B0 high-availability deployment, or about **€47.60/month** for Balanced B1 in private-endpoint deployments. Those charges are gone; the replacement Table storage is normally well under **€1/month**, and only a few euros a month even on a ~200,000-user tenant with the sent-email import enabled.

The previous medium-environment illustration was up to **20,000 users**, **1,000 teams**, around **10,000 hits/audit events daily**, and **one year of collected data**. Those are illustrative workload assumptions, **not a capacity guarantee**. Import choices, event volume, retention and concurrent reporting matter more than user count alone; enhanced usage profiling and larger workloads can require substantially higher SQL tiers. See [Activity & Usage Analytics](Analytics#how-much-extra-resources-are-needed).

### Cost impact of the cache removal

The installer no longer provisions Azure Managed Redis or Azure Cache for Redis. At the West Europe pay-as-you-go rates checked on **30 September 2026**, Azure Managed Redis **Balanced B0** is **€0.0163 per instance-hour** (about **€11.90/month** per instance, or **€23.80/month** with the default high-availability pair). **Balanced B1** is **€0.0326 per instance-hour** (about **€23.80/month** per instance, or **€47.60/month** with high availability). A legacy classic Basic C0 cache is **€0.0189/hour** (about **€13.80/month**).

For upgrade cleanup and one-off import effects, see [Upgrading from a release that used Redis](Upgrade%20from%20Redis#upgrading-from-a-release-that-used-redis). Runtime state now uses Azure Table storage in the existing storage account: **€0.0003 per 10,000 transactions** and **€0.0386 per GB-month** for LRS under the same pricing assumptions. The `AnalyticsState` table is small — last-run stamps, delta tokens and delegated Teams tokens — so the practical cost is usually negligible compared with App Service and SQL.

## Architecture diagram

The current architecture, showing every component above and how data flows between them, is on **[How it works](How%20It%20Works#the-big-picture)**.

<details>
<summary>The original architecture diagram (historical)</summary>

The original diagram shows the first SharePoint and audit data path. It predates runtime state in Table storage, Copilot and the optional AI features, and its Continuous Export and blob-retention path isn't how the importers work today.

![The original architecture diagram](media/architecture.jpg)

</details>