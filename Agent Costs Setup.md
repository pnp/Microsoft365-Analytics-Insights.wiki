# Agent costs setup

The **Agent costs** page in the [web portal](Web%20Portal) shows what Microsoft billed for your Copilot Studio agents (Copilot Credits), plus optional Azure spend. It stays empty until you switch on at least one of two **opt-in** imports and grant the permissions below.

Both imports are off by default. The installer's *Test Configuration* does not check them, so confirm the result after the first import cycle (step 5).

| Import | Installer checkbox | Where the data comes from | What you must grant |
|-|-|-|-|
| Copilot Studio credits | **Copilot Studio credits** | The Power Platform licensing API | A Power Platform role for the app registration |
| Azure costs | **Azure costs** | Azure Cost Management | `Cost Management Reader` on each scope, plus the `AzureCostScopes` app setting |

Both run once a day by default, so allow a full cycle before expecting figures.

## 1. Switch the imports on

Tick **Copilot Studio credits** and/or **Azure costs** on the installer's Targets tab, then install or upgrade. Until one is on, the page tells you neither import is switched on.

## 2. Copilot Studio credits

Assign the **Power Platform reader** role at **tenant scope** to the service principal of the runtime app registration. Use the Power Platform admin centre, or the Power Platform authorization API (`POST https://api.powerplatform.com/authorization/roleAssignments?api-version=2024-10-01`). The installer does not do this for you.

> **A 401 or 403 does not always mean a missing role.** Microsoft has not confirmed that this API accepts an application-only token. If the role is assigned and the import still fails, the API may currently require a signed-in administrator. In that case switch the import off. No other import is affected.

Optional App Service application settings:

| Setting | Default | Meaning |
|-|-|-|
| `CopilotStudioCreditsIntervalHours` | `24` | Minimum hours between runs. `0` removes the limit. |
| `CopilotStudioCreditsTrailingWindowDays` | `7` | How many days back each run re-reads (maximum 180). |

Per-person figures appear only if your tenant's API offers them. Otherwise you see the per-agent view only.

## 3. Azure costs

1. Grant the service principal **Cost Management Reader** on each scope you want to import. For a subscription or resource group this is an Azure role assignment. For EA or MCA billing accounts it is a billing-portal assignment.
2. Set the **`AzureCostScopes`** application setting to the scope(s), separated by `;`, for example `/subscriptions/00000000-0000-0000-0000-000000000000`. With no scope the import does not run. There is no default.

Optional application settings:

| Setting | Default | Meaning |
|-|-|-|
| `AzureCostMeterFilterValues` | *(empty: every meter)* | Values to narrow the import to. Pay-as-you-go Copilot Credits (Cowork, Copilot Studio and Work IQ API together) are billed under the `Microsoft Copilot Studio` service. |
| `AzureCostMeterFilterDimension` | `ServiceName` | What the filter values match against. `MeterCategory` and `Meter` also work. |
| `AzureCostGroupBy` | `ResourceId;Meter` | Up to **two** dimensions; extras are ignored. `TagKey:<tag name>` groups by a tag, which is the only way to tell Cowork apart from Copilot Studio. It uses one of the two slots. |
| `AzureCostTrailingWindowDays` | `5` | How many days back each run re-reads. Azure keeps amending a billing period for about five days after it ends. |
| `AzureCostIntervalHours` | `24` | Minimum hours between runs. `0` removes the limit. |

Azure costs are estimates until Microsoft closes the billing period. They can't be attributed to individual people, because Azure bills by resource.

## 4. Who can see what

Per-person credit rows need the **See PII** portal role. Aggregate figures are visible to every signed-in user. See [Security & permissions model](Security%20Model).

## 5. Check it worked

After one import cycle, open **Insights → Agent costs**. If the page is empty it says why:

| Message | What to do |
|-|-|
| Neither agent cost import is switched on | Do step 1. |
| Copilot Studio credit import is failing | Check the role in step 2, or whether Microsoft is refusing application-only access. |
| Import ran but found no billed agent usage | Normal for a tenant with no Copilot Studio agents, or none that have used credits yet. |
| Azure cost import is failing, or has not stored anything yet | Check the role and `AzureCostScopes` in step 3. |
| Query matched no spend | The meter filter matches nothing. Compare it with a cost export from the same scope. |
