# Agent costs setup

The **Agent costs** page in the [web portal](Web%20Portal) shows what Microsoft billed for your Copilot Studio agents (Copilot Credits), plus optional Azure spend. It stays empty until you switch on at least one of two **opt-in** imports and grant the permissions below. Both are off by default, and neither is verified by the installer's *Test Configuration*, so check the outcome after the first import cycle.

| Import | Installer checkbox | Source | Needs |
|-|-|-|-|
| Copilot Studio credits | **Copilot Studio credits** | Power Platform licensing API (`api.powerplatform.com`, `MCSMessages` entitlement) | A Power Platform RBAC role on the app registration's service principal |
| Azure costs | **Azure costs** | Azure Cost Management (`management.azure.com`) | `Cost Management Reader` on each scope, and the `AzureCostScopes` app setting |

Both run once a day by default. Allow a full cycle before expecting figures.

## 1. Switch the imports on

Tick **Copilot Studio credits** and/or **Azure costs** on the installer's Targets tab (`ImportTaskSettings.CopilotStudioCredits` / `AzureCostManagement` in the saved configuration), then install or upgrade. Until one is on, the page says neither import is switched on.

## 2. Copilot Studio credits

Assign the **Power Platform reader** role at **tenant scope** to the runtime app registration's service principal, either in the Power Platform admin centre or with `POST https://api.powerplatform.com/authorization/roleAssignments?api-version=2024-10-01`. The installer does not do this.

> **A 401/403 does not always mean a missing role.** Microsoft has not confirmed that the licensing entitlement routes accept an application-only token. If the role is assigned and the import still fails, the API may currently require a signed-in administrator. Switch the import off; no other import is affected.

Optional app settings (App Service application settings):

| Setting | Default | Meaning |
|-|-|-|
| `CopilotStudioCreditsIntervalHours` | `24` | Minimum hours between runs. `0` disables the gate. |
| `CopilotStudioCreditsTrailingWindowDays` | `7` | Days re-read on each run (maximum 180). |

Per-person figures appear only if your tenant's licensing API offers them; otherwise you see the per-agent view only.

## 3. Azure costs

1. Grant the service principal **Cost Management Reader** on each scope to import. For a subscription or resource group this is an Azure RBAC assignment. For EA/MCA billing accounts it is a billing-portal assignment.
2. Set the **`AzureCostScopes`** app setting to the scope(s), separated by `;`, for example `/subscriptions/00000000-0000-0000-0000-000000000000`. With no scope the import refuses to run; there is no default.

Optional app settings:

| Setting | Default | Meaning |
|-|-|-|
| `AzureCostMeterFilterValues` | *(empty = every meter)* | Values to filter to. Pay-as-you-go Copilot Credits (Cowork, Copilot Studio and Work IQ API together) are billed under the `Microsoft Copilot Studio` service. |
| `AzureCostMeterFilterDimension` | `ServiceName` | Dimension the filter values match (`MeterCategory` and `Meter` also work). |
| `AzureCostGroupBy` | `ResourceId;Meter` | Up to **two** dimensions; extras are dropped. `TagKey:<tag>` groups by a tag, which is the only way to separate Cowork from Studio. It uses one of the two slots. |
| `AzureCostTrailingWindowDays` | `5` | Days re-read each run. Azure amends an open billing period for about five days. |
| `AzureCostIntervalHours` | `24` | Minimum hours between runs. `0` disables the gate. |

Azure costs are estimates until Microsoft closes the billing period, and can't be attributed to people: Azure bills by resource.

## 4. Who can see what

Per-person credit rows and their exports need the **See PII** portal role. Aggregates are visible to every signed-in user. See [Security & permissions model](Security%20Model).

## 5. Check it worked

After one import cycle, open **Insights → Agent costs**. The page explains why it is empty:

| Message | Meaning |
|-|-|
| Neither agent cost import is switched on | Step 1 not done. |
| Copilot Studio credit import is failing | Step 2: role missing, or Microsoft refuses application-only access. |
| Ran successfully but found no billed agent usage | Normal for a tenant with no Copilot Studio agents, or none that have consumed credits. |
| Azure cost import is failing / has not stored anything | Step 3: role or `AzureCostScopes`. |
| Query matched no spend | The meter filter matches nothing. Compare it with a cost export from the same scope. |

Each run's outcome is also recorded in the `agent_cost_import_log` table.
