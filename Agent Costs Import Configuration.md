[Agent Costs](Agent%20Costs) → **Agent Costs Import Configuration**

## Configuring Azure Cost Management access

1. Decide which **scopes** to read. A scope is a full resource path, most commonly a subscription:
   `/subscriptions/00000000-0000-0000-0000-000000000000`
   Billing-account, management-group, department and enrollment-account scopes are also supported.

2. Grant the runtime service principal **`Cost Management Reader`** on each scope. For subscriptions and management groups this is a normal Azure RBAC assignment (Access control (IAM) → Add role assignment). For **EA and MCA billing-account** scopes the equivalent role is granted in the billing portal, *not* through Azure RBAC.

3. For an **EA enrollment**, also make sure the *"AO view charges"* policy is enabled, or the subscription-scoped queries return nothing. For a **Microsoft Customer Agreement**, a Billing profile owner must allow Azure charges to be visible to subscription-scope users, or the same happens.

4. Set `AzureCostScopes` (below) and restart the web-job.

If the service principal is not authorised you will see the import log entry name the `Cost Management Reader` role explicitly.

---

## Turning the imports on

Tick these in the installer, on the **Targets** page (each has a **needs setup** link beside it):

- **Copilot Studio credits**
- **Azure costs**

Both are off by default, and neither does anything until the matching permission above is in place.

## Application settings

Set these on the **App Service** (Configuration → Application settings). None are required except `AzureCostScopes`, which the Azure import will not run without.

| Setting | Default | What it does |
|---|---|---|
| `CopilotStudioCreditsIntervalHours` | `24` | Minimum hours between Copilot Studio credit imports. `0` runs every cycle: with the usage reports import that requests a new report as soon as the previous one is stored, against Microsoft's tenant-wide limits, so use it only while testing. |
| `CopilotStudioCreditsTrailingWindowDays` | `28` (`7` on Stable 1861 and earlier) | How many complete days, ending yesterday, each run asks Microsoft's usage report for, so restated usage days are corrected. With the usage reports import the default and the cap are both **28**: Microsoft's report lookback is 30 days by default, and 28 is the window verified against the live service. Stable 1861 and earlier allowed 180. Days older than the window, and days the report has no rows for, keep the figures already stored. |
| `AzureCostScopes` | *(none)* | **Required for the Azure import.** Semicolon-separated Cost Management scopes. |
| `AzureCostMeterFilterValues` | *(none)* | Semicolon-separated values to filter to. For Copilot spend use **`Microsoft Copilot Studio`** (see below). **Empty means import every meter at the scope.** |
| `AzureCostMeterFilterDimension` | `ServiceName` | Which dimension the filter matches. `MeterCategory` and `Meter` are the other sensible choices. |
| `AzureCostGroupBy` | `ResourceId;Meter` | Which two dimensions to group by. **Cost Management allows a maximum of two** — more are ignored. An entry `TagKey:<tag name>` groups by a tag instead of a dimension, for example `ResourceId;TagKey:serviceName` — see [Microsoft Cowork](Agent%20Costs%20Verification%20and%20Troubleshooting#microsoft-cowork). |
| `AzureCostTrailingWindowDays` | `5` | Minimum days back to re-read. The import automatically reaches further when an older billing period is still open. Raise it (for example to `60`) for a first run that should cover more than the current month. |
| `AzureCostIntervalHours` | `24` | Minimum hours between Azure cost imports. Set it to `1` while testing a new filter or grouping, then set it back. `0` re-runs even a successful import on every cycle, spending the same Cost Management quota each time — avoid leaving it there. (A throttled run is retried on the next cycle at any interval; see [HTTP 429](Agent%20Costs%20Verification%20and%20Troubleshooting#the-azure-import-fails-with-http-429-throttled).) |

### Finding the right meter filter

**For Copilot spend, filter on `Microsoft Copilot Studio`.** Microsoft bills Copilot pay-as-you-go consumption to Azure under that service name. The public [Azure Retail Prices API](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Microsoft%20Copilot%20Studio%27) lists its meter **`Pay As You Go Copilot Credit`** (effective 1 September 2025) alongside the older **`Pay As You Go Message`**, which is still listed; filtering on the service rather than the meter catches both. With the default `ServiceName` dimension:

```
AzureCostMeterFilterValues = Microsoft Copilot Studio
```

To find anything else, you can leave `AzureCostMeterFilterValues` empty for one run. The import then brings back **every meter at the scope**, including your ordinary infrastructure spend. Look at the Azure breakdown on the Agent costs page, identify the service or meter you care about, then set the filter and let the next run replace the data.

> ⚠️ **Avoid an unfiltered run on a large subscription or management group.** It is one row per resource, meter and day. Up to and including build 1838, storing a large result gets quadratically slower (measured: 20,000 rows took 167 seconds; 100,000 rows would take roughly an hour), and it runs inside the importer's cycle. A very large result can also exceed the import's 200-page safety limit, in which case nothing is stored and the import retries on the next cycle. Stable 1852 stores rows in linear time, but filtering first is still the better habit.

> The import **replaces** each scope's *refresh window* on every run, so narrowing the filter removes the rows in that window that no longer match. The window always covers the current billing month (and the previous one until the 8th), so a change made early in the month rewrites the whole month. Rows older than the window keep the filter they were imported with.

### About `AzureCostGroupBy`

Cost Management permits only **two** group-by clauses per query. Whichever dimensions you do not group by are simply not returned, and the portal will not offer them as a breakdown option.

The default `ResourceId;Meter` is chosen because a resource ID contains the subscription and resource group, so two groupings still yield four usable dimensions. Choosing `ServiceName;Meter` instead gives you service-level reporting but loses per-resource detail. The page only offers a breakdown for a dimension that some stored row has a value for — so the **Service** breakdown needs `ServiceName` as one of the two groupings (filtering on it is not enough), and the **Tag value** breakdown appears only once at least one row carries a tag value.

`TagKey:<tag name>` uses one of the two slots to group by a tag. The query API returns tags **only** when grouped by them. The result is stored in `tag_key` / `tag_value`, and the Agent costs page offers a **Tag value** breakdown. The trade-off is real: with `ResourceId;TagKey:serviceName` the meter is not returned, so `meter_name` is empty for those rows — and the page's summary shows no credit quantity once more than one tag value has spend, because it only totals a quantity when a single meter/tag combination contributes.

> Changing the grouping mid-month is safe for the refresh window, but rows older than it keep the grouping they were imported with. A breakdown across the change will show a **"Not reported"** bucket on whichever dimension the older or newer rows lack.

---

[Return to Agent Costs](Agent%20Costs) · [All topics in this guide](Agent%20Costs#guide-topics)

[Previous: Agent Costs Billing Connection](Agent%20Costs%20Billing%20Connection) · [Next: Agent Costs Verification and Troubleshooting](Agent%20Costs%20Verification%20and%20Troubleshooting)
