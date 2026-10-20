>This is optional

If you need to ensure that all endpoints are private, you can integrate with a virtual network and restrict access to each resource via the same VNet.

Example network:

The resources in Azure should be accessible only via private IP addresses, accessible optionally via another private, on-premises network.

## Automated Setup (Installer)

The installer now supports private VNet configuration out of the box. When the **Networking** option is enabled in the installer UI, the following is set up automatically:

![Networking tab in the installer](media/screenshots/installer-tab-networking.png)

### What the Installer Creates

1. **Virtual Network (VNet)** with two subnets:
   - A **default subnet** (e.g. `default` at `10.0.0.0/24`) used for the private endpoints of all PaaS resources
   - A **dedicated App Service integration subnet** (e.g. `app-integration` at `10.0.2.0/24`) delegated to `Microsoft.Web/serverFarms` for outbound App Service VNet integration

   Both VNet address space and subnet prefixes are configurable in the Networking page of the installer.
2. **Private Endpoints** for all PaaS resources (placed on the default subnet):
   - SQL Server (default name `pe-{name}-sql`, group: `sqlServer`)
   - App Service (default name `pe-{name}-app`, group: `sites`)
   - Storage Account — **blob and table** (default names `pe-{name}-blob` and `pe-{name}-table`, groups: `blob` and `table`)
   - Key Vault (default name `pe-{name}-vault`, group: `vault`)
   - Service Bus (default name `pe-{name}-sb`, group: `namespace`)
   - Cognitive Services (default name `pe-{name}-cognitive`, group: `account`) — if enabled
   - Automation Account (default name `pe-{name}-automation`, group: `DSCAndHybridWorker`) — only if Graph usage reports / runbooks are enabled

   Endpoint names can be overridden per resource via the `CustomEndpointNames` setting in the saved installer config.
3. **Private DNS Zones** with VNet links and PE zone groups for automatic DNS resolution:
   - `privatelink.database.windows.net` (SQL)
   - `privatelink.azurewebsites.net` (App Service)
   - `privatelink.blob.core.windows.net` (Storage — blob)
   - `privatelink.table.core.windows.net` (Storage — table)
   - `privatelink.vaultcore.azure.net` (Key Vault)
   - `privatelink.servicebus.windows.net` (Service Bus)
   - `privatelink.cognitiveservices.azure.com` (Cognitive Services)
   - `privatelink.azure-automation.net` (Automation Account — only if runbooks are enabled)

   DNS zone deployment is optional — set `DeployDnsZones` to `false` in the installer config if you manage DNS yourself (for example with on-premises DNS or Azure DNS Private Resolver). In that case, only private endpoints and VNet integration are created and you must register the private IPs in your own DNS infrastructure.
4. **SKU selection on creation** for VNet compatibility (the installer only sets these SKUs when **creating** the resource — existing resources are **not** upgraded automatically; see the limitations below):
   - Service Bus: created at **Premium** (private endpoints require Premium)
   - SQL Database: created at **S2** when networking is enabled
5. **App Service VNet integration** — the installer configures the App Service to use the `app-integration` subnet (`VirtualNetworkSubnetId`) and enables **Route All** (`IsVnetRouteAllEnabled = true`) on the site config so all outbound traffic flows through the VNet.
6. **App Service configuration** for private DNS resolution:
   - `WEBSITE_VNET_ROUTE_ALL` = `1` — routes all outbound traffic through the VNet
   - `WEBSITE_DNS_SERVER` = `168.63.129.16` — uses Azure DNS for private DNS zone resolution
7. **Hybrid Runbook Worker** (optional) — if a VM resource ID is provided in the Networking config, the installer creates a hybrid worker group on the Automation Account, registers the VM, and installs the `HybridWorkerForWindows` extension. See [Hybrid Worker VM Requirements](#hybrid-worker-vm-requirements).

### What You Still Need to Do Manually After the Installer

The installer does not handle the following steps, which must be completed manually:

1. **Disable public access** on individual resources (SQL, Storage, Key Vault, Service Bus, Cognitive Services, App Service, etc.). The installer creates private endpoints but leaves public network access enabled so that the installer itself (and any current connections) can keep working. Once you have verified private connectivity, lock each resource down via its **Networking** blade.
2. **Upgrade existing resources to a supported SKU** — the SKU enforcement above only applies to **newly created** resources. If you re-run the installer against an environment that already has a Standard Service Bus namespace or Basic SQL Database, those will **not** be upgraded automatically (Service Bus in particular cannot be upgraded in place — see the note below). Plan to recreate or migrate them before enabling networking.
3. **Application Insights & Log Analytics** — private link scope configuration for monitoring. See [Application Insights](#application-insights) and [Log Analytics](#log-analytics).
4. **Disable call imports** — webhook-based call tracking does not work with private endpoints. See [Disable Call Imports](#disable-call-imports).
5. **Power BI** — if using PBI reports with private SQL. See [Power BI Service](#power-bi-service-optional).

### Returning to public connectivity (pending release)

Merged into `dev` in [PR #760](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/760), but not yet released.

Builds containing the prospective networking-cleanup change can reverse private networking **only when the saved installer file proves this build created the specific artifacts**. This does not recover historical ownership, and it is not automatic cleanup for legacy or adopted endpoints.

Keep and back up the **original saved installer JSON** and use that same file for reruns. Its `PrivateNetworking` manifest records creation intent, confirmed ownership, resource relationships and partial cleanup progress. Runtime/SQL configuration snapshots deliberately omit this authority. Do not hand-edit owner flags/tokens, copy the manifest into another resource group, discard it to bypass an error, or start from a fresh config to force deletion.

**VNet enabled + public access allowed is hybrid connectivity**, not a cleanup request. Turning VNet **off** requests the guarded transition. Review the deployment confirmation and use an exclusive change window: stop competing installer/network changes, and plan for public/private route changes.

**An unverifiable legacy resource can stop the entire installation.** With VNet turned off, discovering a relevant resource without confirmed creator provenance blocks the transition **before unrelated provisioning tasks run**. The installer does not merely skip deletion and carry on. If no connectivity transition is intended, retain the existing VNet configuration. For a public transition, the network owner must resolve the reported ownership/dependency issue through the manual-review process below; the read-only inventory report does not grant deletion authority.

Before enabling public access or deleting anything, the installer preflights the recorded artifacts and their current relationships. It enables and reads back public access on the supported target before removing its owned endpoint. It removes only confirmed owned DNS groups with unchanged, exclusive records, waits for those records to disappear, and checkpoints each successful step. It can detach its recorded App Service integration and restore the prior route-all state. Only its exact Key Vault subnet rule is removed; unrelated firewall/IP rules remain.

The installer **never deletes whole DNS zones, VNets, subnets or resource groups**. Shared/adopted links and foreign records remain. An owned link is removable only when its zone is empty apart from SOA and no other discovered endpoint group still uses it. Shared DNS that can affect resolution leaves the explicit `PublicSharedDnsReviewRequired` state, not a claim that public connectivity is finished.

Another endpoint zone group referencing the same record blocks teardown **even when its addresses are unchanged**. An unavailable same-zone dependency inventory blocks too: matching saved addresses do not prove exclusive ownership. A disconnected endpoint is reported and blocked, never silently recreated or adopted.

| Outcome | Operator action |
|---|---|
| Legacy, adopted, unconfirmed or changed artifact | Restore the original valid manifest if one exists; otherwise have the network owner review and manually clean the exact artifact/dependencies outside the installer, then rerun. There is no adoption switch. |
| Storage has an operator **Deny** firewall policy | Obtain approval and change that policy manually if public connectivity is intended. Cleanup does not blanket-open it. |
| Partial failure / `PublicTransitionPending` | Preserve the saved file, correct the reported failure and rerun. A checkpoint failure blocks further mutation; pending is not success. |
| `PublicSharedDnsReviewRequired` | Ask the DNS owner to review retained shared zones/links and public fallback before treating the transition as complete. |
| Retained empty owned zones | They are intentional leftovers without broad deletion authority; remove manually only after the DNS owner confirms they are unused. |

#### Read-only review for legacy installations

PR #760 also proposes a separate inventory command:

```text
AnalyticsInstaller.exe --review-networking <saved-config.json> <new-private-report.json>
```

Supply the existing config password through the launching process's `M365_ANALYTICS_CONFIG_PASSWORD` environment variable, **never a command-line argument**, and clear it afterwards. Use a new report filename in an existing protected operator directory outside every Git checkout/worktree, including ignored folders and worktrees whose `.git` marker is a file. Junction/symbolic-link paths are rejected. The shared private-artifact guard checks before config/credential/ARM work and again immediately before report creation; this is not an atomic filesystem sandbox, so do not use a directory writable by competing processes. The command refuses overwrite and times out after ten minutes. Wait for completion and check its exit code; starting a Windows executable is not proof of success. Follow organisational executable policy rather than disabling endpoint protections.

The command acquires the saved installer credential's ARM token, then makes **ARM read requests only**. Token acquisition may POST to Entra. It does not deploy, checkpoint ownership, adopt, enable public access, alter firewalls or delete. Failed reads/writes are errors, not a partially collected report presented as complete.

The private report inventories endpoints (including disconnected and unrelated ones), DNS groups/records/VNet links, configured App Service integration and Key Vault subnet rules, missing recorded artifacts and retired Redis resources. It excludes credentials and the ownership token. **It is not an ownership manifest:** `ReadOnly=true`, `DeletionAuthorized=false` and `PublicDnsVerified=false` are intentional. Current names, tags and relationships never confer deletion authority.

Reports contain real environment identifiers: **keep them private; never attach them to a public issue, PR or wiki**. Inventory covers the selected resource group and configured/recorded relationships, not every cross-resource-group/subscription dependency, DNS forwarder or data-plane policy, and it is not an atomic snapshot.

For legacy cleanup the network owner must independently establish creator history and shared consumers from original deployment/change records, then obtain separate approval for the exact manual child-resource changes. There is no automatic legacy adoption/deletion switch. Redis is retired from current provisioning and needs the same separate owner-reviewed manual process; do not guess ownership from its name or delete its whole private DNS zone.

**Acceptance gate:** synthetic SDK and persistence tests are not proof of Azure DNS propagation or data-plane access. Before production use, validate in an authorised disposable environment: each supported resource/SKU (SQL, Storage blob/table, Key Vault, Service Bus, App Service, Cognitive Services/Foundry and Automation), missing-artifact reruns, partial failures, policy restrictions, record-removal propagation, and another endpoint sharing a DNS zone. Test public-name resolution and actual application connectivity **from inside the old VNet** after cleanup. Revalidation and conditional link deletion reduce races, but not every provider operation supports conditional writes; concurrent external writers are not certified safe.

### Hybrid Worker VM Requirements

When VNet is enabled, the installer also configures an **Azure Automation Hybrid Worker Group** so that automation runbooks can execute within the private network. The installer automatically:

- Creates a hybrid worker group in the Automation Account
- Installs the **HybridWorkerForWindows** VM extension on the specified VM
- Registers the VM as a hybrid worker with the Automation Account

**VM prerequisites** for the hybrid worker:

| Requirement | Details |
|---|---|
| **Operating System** | Windows Server 2016 or later (64-bit) |
| **PowerShell** | **PowerShell 7.2 or later** must be installed on the VM ([download](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows)) |
| **.NET Framework** | .NET Framework 4.6.2 or later |
| **Network** | The VM **must be connected to the same VNet** (or a peered VNet) used by the private endpoints |
| **Outbound connectivity** | The VM needs outbound HTTPS (443) access to Azure Automation endpoints and Azure AD for registration |

> **Note**: The hybrid worker extension installation is treated as non-fatal by the installer. If it fails (e.g. the VM is unreachable or missing prerequisites), the rest of the installation will continue. You can verify the extension status in the Azure portal under **Virtual Machine → Extensions + applications** and retry manually if needed.

For full details on hybrid worker requirements, see the [Azure Automation Hybrid Runbook Worker documentation](https://learn.microsoft.com/en-us/azure/automation/automation-hybrid-runbook-worker#prerequisites).

## Limitations

In this mode, the system does have some limitations around data collection and configuration.

* **Teams call-record imports require a publicly reachable App Service endpoint.** Microsoft Graph delivers call-record notifications through webhooks, which cannot reach a private-only App Service. If the App Service is private-only, disable call imports; the rest of the solution can still be deployed privately.

---

## Manual Setup Guide

The following sections describe how to configure private endpoints manually, either as an alternative to the installer or to complete the steps the installer does not cover.

## VNet Configuration

For these steps to work, we need a virtual network (VNet) pre-configured with x2 subnets - a default one and then one for app services.


All the dependencies will use the default subnet, and the app service will integrate with a second one.

Private endpoints are created on the VNet and add DNS zones for each resource as needed, so that each service has a private, internal IP address.

A private endpoint provides a private address and DNS mapping. **Resolution is not connectivity or authorisation**: test name resolution and HTTPS from every intended client. A failed ICMP ping does not establish that an Azure PaaS endpoint is unreachable.

For example, from a permitted machine test `Test-NetConnection contosoanalytics.scm.azurewebsites.net -Port 443` (synthetic hostname), then confirm the required authenticated operation. A private DNS answer with no network path still fails; a network connection with no data-plane role still fails.


Your own infrastructure may have different requirements.

**Important**: if you have your own DNS infrastructure to integrate with, please add verification steps for each Azure service added below.

## Configure Services for Private Access Only

In this guide, we assume that you have a working system created by either the installer or the manual configuration method.

> **Note**: If you used the installer with VNet enabled, private endpoints and DNS zones for the services below (SQL, App Service, Storage, Key Vault, Service Bus, Cognitive Services and — if Graph usage reports are enabled — the Automation Account) are already created. You may still need to disable public access on each resource.

### App Service

Add a private endpoint so access to it is restricted. In the "networking" blade of the app service:


<https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview>

Next, we need to integrate the app service into our VNet so the web-jobs can access private resources. Back in the networking blade click "VNet integration"



> **Note**: When using the installer with VNet enabled, this outbound VNet integration is configured automatically against a dedicated `app-integration` subnet (delegated to `Microsoft.Web/serverFarms`). The `WEBSITE_VNET_ROUTE_ALL` and `WEBSITE_DNS_SERVER` app settings are also set automatically. The steps below only apply when configuring an existing environment manually.

#### VNet Integration Subnet Requirement

App Service VNet integration requires a **dedicated subnet** delegated to `Microsoft.Web/serverFarms`. You cannot use the same subnet that contains your private endpoints or VMs. The installer creates this subnet automatically (default name `app-integration`, default range `10.0.2.0/24`). If you are configuring this manually, create one with:

```bash
az network vnet subnet create \
  --resource-group <your-rg> \
  --vnet-name <your-vnet> \
  --name app-integration \
  --address-prefixes 10.0.2.0/24 \
  --delegations Microsoft.Web/serverFarms
```

A `/28` is the minimum size, but `/24` is recommended. Once created, select this subnet when configuring VNet integration on the App Service.

> **Troubleshooting**: If you disable public access on Service Bus (or other resources) and the App Service returns `401 - IP has been prevented to connect to the endpoint`, this means the App Service is still routing traffic via its public IP. Verify:
> 1. VNet integration is configured with the dedicated subnet above
> 2. **Route All** is enabled (`WEBSITE_VNET_ROUTE_ALL` = `1`)
> 3. The `privatelink.servicebus.windows.net` (or relevant) private DNS zone is **linked to the VNet** used by the App Service integration
>
> You can confirm DNS resolution from the App Service using Kudu console: `nameresolvercli <namespace>.servicebus.windows.net` — it should return the private IP (e.g. `10.0.0.x`), not a public IP.

Now, any HTTP calls from outside the private network will not arrive at the app service.

### SQL Server

Restrict public access and enable a private endpoint.



This will create a network interface for the private endpoint:


Select the same VNet.


You may wish to create a specific IP address. We're going for automatic configuration.


Keep the SQL connection's **normal `<server>.database.windows.net` FQDN** and make it resolve privately. Do not substitute a private IP or `<server>.privatelink.database.windows.net`; [Azure SQL requires the normal FQDN](https://learn.microsoft.com/en-us/azure/azure-sql/database/private-endpoint-overview).

### Service Bus

Private endpoints and network isolation require a **Premium** tier service-bus.

> **Note**: The installer creates new Service Bus namespaces at Premium tier when VNet is enabled. However, existing non-Premium namespaces **cannot be upgraded in-place** - Azure does not support this. The installer will log an error with a link to the [migration documentation](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-migrate-standard-premium). You will need to create a new Premium namespace and migrate manually.

#### Teams calls import needs Service Bus on Premium in a private deployment

Service Bus is used by **one** thing: the **Teams calls import**. It's the queue (`graphcalls`) that call-record notifications land in.

Because a private endpoint requires Premium, a private deployment has only three valid combinations. If a **Standard** namespace has public network access disabled, it can be reached *neither* publicly *nor* privately, and the calls import fails at runtime with a message that looks like an authentication problem but isn't:

```
Put token failed. status-code: 401, status-description: Ip has been prevented to connect to the endpoint.
   ... Virtual Network service endpoints / IP Filters ...
```

That's a **network-layer rejection** — the connection is blocked before the token is even checked — so no amount of RBAC/permission fixing will help.

| Option | What to do | Result |
|-|-|-|
| **(a) Premium + private queue** | Migrate/recreate the namespace, create the endpoint/DNS and re-run setup | The **queue** is private; calls still require a Graph-reachable public webhook |
| **(b) Keep Service Bus public** | Use an approved public-namespace configuration with RBAC | Calls work only if the webhook is also reachable; the namespace is not necessarily the only public resource |
| **(c) Turn the feature off** | Untick Service Bus in the installer (`ServiceBusEnabled`) and disable the Teams calls import | No Service Bus at all, no calls data |

**What the installer does about it:** if you choose a private deployment while the Teams calls import is on, the installer shows a **warning dialog before the install starts**. If it then finds the existing namespace is not Premium, it **deliberately leaves public network access enabled** on that namespace (option b) rather than disabling it and leaving the queue unreachable, logs a prominent warning, and repeats it in the install summary with a suggested next step. It also **skips** creating the Service Bus private endpoint and its `privatelink.servicebus.windows.net` DNS zone, since a VNet-linked zone with no endpoint behind it would break resolution of the public endpoint too.

The web portal's **Administration → Service health** page also flags this: if the Teams calls queue can't be read and the error looks like an IP/VNet block, the Service Bus component shows a warning that names the Premium requirement.


Do not assume a non-Premium namespace becomes Premium simply by re-running the installer. Plan a supported [Standard-to-Premium migration](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-migrate-standard-premium), or recreate the required queue/configuration on Premium as appropriate. Confirm endpoint resolution and data-plane access before disabling public access. A deployment with **every endpoint private cannot receive Graph notifications**.

### Storage Account

For storage, we need to configure private endpoints for table + blob services.

> **Note**: The installer creates private endpoints for both **blob** and **table** storage when VNet support is enabled. The table endpoint carries `AnalyticsState`, including import checkpoints and Teams delegated tokens.


Create **two** endpoint sub-resources, `blob` and `table`, with the corresponding `privatelink.blob.core.windows.net` and `privatelink.table.core.windows.net` zones linked to the integration/client VNet. A blob endpoint alone cannot carry `AnalyticsState` or Table checkpoints. Verify both services with their documented identities; a firewall rejection can resemble a permissions failure.

### Key Vault

The installer creates a private endpoint for Key Vault automatically. To disable public access, go to the Key Vault networking blade and set "Allow access from" to "Private endpoint only".

> **Note**: If public access is disabled before the installer finishes adding secrets, the installer will log an error (HTTP 403) and continue. You can add secrets manually afterwards from within the VNet.

### Optional: Language Service

Language service is optionally used for Teams channel sentiment analysis and other areas of Microsoft 365. If your configuration doesn't include this, you don't need to follow this step.

![A screenshot of a computer Description automatically generated](media/private-endpoints-optional-language-service.png)

Disable public access and save changes.


Use the `account` sub-resource and its supported Cognitive Services private DNS zone. Keep the configured service endpoint; test private resolution and the actual enrichment call. A CNAME is not an inference-role grant.

### Optional: prompt-categorisation backend (upcoming)

The opted-in installer service creates an OpenAI `account` endpoint and optional **`privatelink.openai.azure.com`** zone. Test the configured resource origin from the importer and grant **Cognitive Services OpenAI User** to its runtime client-secret identity. Provisioning/network access does not enable the separate durable processing opt-in.

Bring-your-own deployments need equivalent approved routing/DNS. A private endpoint or hostname does **not** prove the model's regional/data-zone processing boundary; verify the actual deployment type and [governance terms](Prompt%20Categories).

### Application Insights

> **Note**: Application Insights private link scope is **not** configured by the installer and must be set up manually.

Access to App Insights ingestion and tracking is limited via "Azure Monitor Private Link Scopes" on the "Network Isolation" blade.


Create the Azure Monitor Private Link Scope, add both the Application Insights component and its workspace, then create/link the required private endpoint/DNS. Review Microsoft's [Azure Monitor Private Link guidance](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/private-link-security).

With public ingestion/query access disabled, **SharePoint client browsers must also have approved private connectivity** to send web tracking—not just the importer. Network-denied ingestion can report HTTP 403 with `publicNetworkAccessForIngestion=Disabled`; a SQL or Entra role change does not fix that path.

### Log Analytics

Configure the workspace in the same way as Application Insights.


Important: if you don't configure log analytics with the same Azure Monitor Private Link Scope, no telemetry data will be readable.

## Configure App Services

Once components have been configured, the app service configuration will need to be updated.

> **Note**: If you used the installer with VNet enabled, the app settings `WEBSITE_VNET_ROUTE_ALL` and `WEBSITE_DNS_SERVER` are already configured. The connection strings (SQL, Storage, Service Bus) use the standard public DNS names which automatically resolve to private IPs via the private DNS zones. No manual connection string changes are needed in that case.

### Disable Call Imports

Microsoft Graph call-record webhooks require a publicly reachable App Service endpoint. In an all-private deployment, disable call imports so the solution does not repeatedly try to register an unreachable webhook.

Set **`Calls=False`** in `ImportJobSettings`, preserving the other flags. This disables webhook/call collection, not the separate Teams usage-report import:

![A screenshot of a computer Description automatically generated](media/private-endpoints-disable-call-imports.png)

Save changes.

### App Service Settings for VNet DNS Resolution

When using private endpoints, the app service must route outbound traffic through the VNet so that private DNS zones resolve correctly. The installer sets these automatically, but if configuring manually, add the following app settings:

| Setting | Value | Purpose |
|---|---|---|
| `WEBSITE_VNET_ROUTE_ALL` | `1` | Routes all outbound traffic through the VNet (not just RFC1918) |
| `WEBSITE_DNS_SERVER` | `168.63.129.16` | Uses Azure-provided DNS which resolves private DNS zones |

These settings require the app service to have **outbound VNet integration** configured (see [App Service](#app-service) above).

### Change SQL Connection

> **Note**: If the installer created the environment with VNet enabled, the SQL connection string already uses the standard FQDN (e.g., `myserver.database.windows.net`) which resolves to the private IP via the `privatelink.database.windows.net` DNS zone. No manual change is needed — skip to the next section.

The following applies only when converting an existing (non-VNet) deployment to use private endpoints. Once you disable public network access on the SQL server, the web-jobs will crash with this error:

SqlException: Reason: An instance-specific error occurred while establishing a connection to SQL Server. Connection was denied since Deny Public Network Access is set to Yes. To connect to this server, use the Private Endpoint from inside your virtual network.

Do **not** change the server to its private-link FQDN or IP. Keep, for example, `contosoanalytics.database.windows.net` (synthetic), and fix VNet integration, DNS links/resolution and routing. Validate from the App Service and the installer machine, not only a separate VM.

Then verify both WebJobs complete enabled imports without connection errors. **Running** alone does not prove SQL writes or a complete cycle.

### Service Bus

Equally the service-bus DNS should still work for the same reasons.

## Power BI Service (Optional)

The Power BI service will need to access the private endpoint for SQL if you're using PBI reports - <https://learn.microsoft.com/en-us/power-bi/enterprise/service-security-private-links>
