<a id="guide-topics"></a>
**In this section:** [Private Endpoint Manual Setup](Private%20Endpoint%20Manual%20Setup)

>This is optional

If you need to ensure that all endpoints are private, you can integrate with a virtual network and restrict access to each resource via the same VNet.

The resources in Azure should be accessible only via private IP addresses, accessible optionally via another private, on-premises network.

## Automated Setup (Installer)

The installer now supports private VNet configuration out of the box. When the **Networking** option is enabled in the installer UI, the following is set up automatically:

![Released installer Networking workspace section with synthetic private-network settings](media/screenshots/installer-tab-networking.png)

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

1. **Decide on public network access, in the installer, not by hand.** The installer applies the saved **Allow public network access on Azure PaaS resources** setting (in **Networking**) on **every** run, including upgrades:
   - **Ticked** (the default): public access stays enabled. If you have disabled it by hand on SQL, Key Vault, Service Bus, App Service, Automation or the Azure AI resources, the next installer run, such as your next upgrade, tries to **re-enable** it; Azure Policy may block the attempt. The one exception is a storage account, which the installer never re-enables: it logs a warning instead.
   - **Cleared**: the installer disables public access during the deployment. Run it from a machine connected to the VNet that resolves the private DNS names, or the Key Vault secret upload, the SQL connection test and database upgrade, and the App Service warm-up fail. Those failures don't stop the deployment, but you then have to re-run the installer from inside the network.

   So for a private-only deployment, verify private connectivity first, then clear the setting, save the configuration and deploy. Keep the saved setting matching the access you have approved. A Service Bus namespace that isn't Premium can't have a private endpoint, so the installer keeps its public access enabled, with an error in the log. Application Insights and Log Analytics stay public either way (item 3).
2. **Upgrade existing resources to a supported SKU** — the SKU enforcement above only applies to **newly created** resources. If you re-run the installer against an environment that already has a Standard Service Bus namespace or Basic SQL Database, those will **not** be upgraded automatically (Service Bus in particular cannot be upgraded in place — see the note below). Plan to recreate or migrate them before enabling networking.
3. <a id="application-insights"></a>**Application Insights & Log Analytics** — private link scope configuration for monitoring. See [Application Insights](Private%20Endpoint%20Manual%20Setup#application-insights) and [Log Analytics](Private%20Endpoint%20Manual%20Setup#log-analytics).
4. **Teams calls** — Microsoft Graph delivers call-record notifications to the website's webhook, so keep that webhook reachable by Graph over HTTPS; the Service Bus queue itself can be private. If the App Service is private-only, disable call imports. See [Disable Call Imports](Private%20Endpoint%20Manual%20Setup#disable-call-imports) and [Limitations](#limitations).
5. **Power BI** — if using PBI reports with private SQL. See [Power BI Service](Private%20Endpoint%20Manual%20Setup#power-bi-service-optional).

### Clean up private networking manually

**Since Stable 1875** ([PR #1123](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1123)).

When you move a deployment from private to public networking, the installer removes only the private networking it can prove it created for that deployment. It never removes anything else, and it never deletes a private DNS zone, a virtual network or a subnet.

If something is left, the installer lists it for you:

- **During an install:** a "Manual cleanup needed" warning, then the full list at the end of the log.
- **In Test Configuration:** the same list, when the configuration uses public networking.
- **In a report:** run `AnalyticsInstaller.exe --review-networking <saved-config.json> <new-report.json>` and read the `ManualCleanup` section. Set `M365_ANALYTICS_CONFIG_PASSWORD` first. The report contains resource names and IDs, so keep it private.

For each item you see why it was left, what happens if you leave it, and what to do.

| Why it's left | What it means |
| --- | --- |
| There's no record of who created it | It was created by an installer build before 1854, or by someone else |
| It already existed | The installer reused it and didn't create it |
| Other resources use it | Removing it could break something else |
| It doesn't match this deployment | It connects to something else, or it changed after the installer created it |
| The installer never confirmed creating it | An earlier run was interrupted |

**Does it stop the install?** Items marked "The installer stops until this is gone" do. The switch to public access waits until you've removed them. Other items are only a warning.

**Why it matters:** while a `privatelink` DNS zone is linked to a virtual network, computers in that network keep getting the old private address, or "name not found", even after the resource is public.

#### Steps

Use the commands from your own log or report, because they contain your resource names. Run them in Azure Cloud Shell (Bash), one at a time. The installer never runs them. Skip any step that isn't in your list.

1. **Check that nothing else uses the resources.** Open each one in the Azure portal. For a private DNS zone, check **Recordsets** and **Virtual Network Links**. If you don't recognise something, ask its owner first.
2. **Delete the private endpoints.** Search for **Private endpoints**, open each one and select **Delete**. Do this in a change window: the solution can't reach those resources again until you've run the installer.
3. **Remove DNS records that are still there.** Deleting an endpoint normally removes its own records. Delete only the ones on your list, in the private DNS zone under **Recordsets**.
4. **Unlink the virtual network.** In the private DNS zone, open **Virtual Network Links** and delete the link. If other resources need the zone and your list says to keep the link, edit it and turn on **Enable fallback to internet** instead.
5. **Disconnect the web app.** Open the web app, then **Networking** > **VNet integration**, and select **Disconnect**. This restarts the web app.
6. **Remove the subnet from the key vault firewall.** Open the key vault, then **Networking** > **Firewalls and virtual networks**, remove the subnet and select **Apply**.
7. **Delete a private DNS zone only if it's empty and unused.** **Recordsets** must show only the `@` SOA record, and **Virtual Network Links** must be empty. Deleting a zone deletes every record in it. Keeping an empty zone does no harm.
8. **Check the result.** If an item stopped the installer, run the installer again with the same configuration; it turns public access back on. Otherwise run Test Configuration. Anything you've removed is no longer listed.

**If something else in the same virtual network needs the DNS zone** and your list says the link stops the installer, don't unlink it. Keep the deployment on private networking until nothing else needs the zone.

**If you see "Couldn't check for leftover private networking"**, something may still be left. The installer account needs to read private endpoints, private DNS zones, the web app and the key vault in the resource group. The Contributor role covers this. Fix the problem, then run Test Configuration again.

Only the deployment's own resource group is checked. If your private DNS zones are in another resource group, check them yourself.

<a id="returning-to-public-connectivity-pending-release"></a>
### Returning to public connectivity

**Released in 1854** through [PR #760](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/760). Creator provenance is prospective, persisted in installer schema 3.4.0; it does not retroactively establish ownership of old network resources.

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

Stable 1854 and later also provide a separate, read-only inventory command:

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

> **Since Stable 1859** ([PR #808](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/808)). Builds before 1859 remove the extension, restart the VM and install the extension again on **every** installer run, even when the worker is healthy. If the installer runs on that VM, the restart stops the installation part-way. From 1859:
>
> - A healthy worker is left alone, and a missing extension is installed without restarting the VM. An extension that is busy (creating, updating or deleting) is left alone too, with a warning. The extension is found whether the installer or the Azure portal installed it; the portal names it `HybridWorkerExtension`.
> - Only an extension in a failed or unknown state is repaired by removing it, restarting the VM and installing it again, and only when the installer can confirm, from the Azure Instance Metadata Service, that it is running on another Azure VM. The installer logs this as a warning.
> - When the installer runs on the worker VM, or can't tell where it runs (as on a laptop, which isn't an Azure VM), it changes nothing and logs an error with the manual steps: uninstall the extension under **Extensions + applications** in the Azure portal, restart the VM, then run the installer again. That run installs the extension without a restart.
> - An extension registered with a different Automation account is never re-pointed; the installer logs an error. If that account no longer uses the VM, uninstall the extension by hand and run the installer again. This includes your own Automation account if it was deleted and created again.
> - A stopped worker VM whose extension is healthy is no longer reported, because a healthy extension is left alone without checking the VM. Check yourself that the VM is running.

For full details on hybrid worker requirements, see the [Azure Automation Hybrid Runbook Worker documentation](https://learn.microsoft.com/en-us/azure/automation/automation-hybrid-runbook-worker#prerequisites).

## Limitations

In this mode, the system does have some limitations around data collection and configuration.

* **Teams call-record imports require a publicly reachable App Service endpoint.** Microsoft Graph delivers call-record notifications through webhooks, which cannot reach a private-only App Service. If the App Service is private-only, disable call imports; the rest of the solution can still be deployed privately.

---
