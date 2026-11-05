[Agent Costs](Agent%20Costs) → **Agent Costs Verification and Troubleshooting**

## Microsoft Cowork

**Pay-as-you-go Cowork spend does reach Azure — under the same service as Copilot Studio and Work IQ API** (and, on the tenant tested, the same `Pay As You Go Copilot Credit` meter). Microsoft documents the shared service directly:

> *"Copilot Cowork, Copilot Studio, and Work IQ API consumption appears under the Microsoft Copilot Studio service rather than separate services for each experience."*
> — [View Copilot Credit consumption in the Microsoft 365 admin center and on your Azure bill](https://learn.microsoft.com/en-us/microsoft-365/copilot/usage-based-billing-compare-dashboard-views)

Asked whether the Azure bill will show a separate Cowork line, the same page answers *"Not currently"* and advises: *"To attribute cost to a specific service, separate it by Azure subscription or resource group, or use service tags as they become available."* A filter on `Microsoft Copilot Studio` therefore gives you all three experiences together. To see Cowork on its own:

- **Separate it by resource group or subscription (documented).** Link Cowork's pay-as-you-go billing to its own resource group or subscription. The default `ResourceId;Meter` grouping keeps the resource group, so the Agent costs page breaks it out with no further configuration.
- **Group by the `serviceName` billing tag (observed, not documented).** On the tenant tested, each usage record carried a `serviceName` tag — values such as `Cowork` and `WorkIQAPI` — added by the billing pipeline. It is **not** an Azure resource tag, so you will not see it on the resource in the portal, and Microsoft does not document it yet ("service tags as they become available"). To try it:

  ```
  AzureCostMeterFilterValues = Microsoft Copilot Studio
  AzureCostGroupBy           = ResourceId;TagKey:serviceName
  ```

  After the next run, open **Agent costs → Azure → Tag value**, or query `SELECT tag_value, SUM(cost) FROM dbo.azure_cost_daily GROUP BY tag_value`. If no row has a tag value, your tenant does not have the tag; go back to the default grouping, because the tag grouping costs you the meter column.

What this can and cannot show:

- **Pay-as-you-go only.** Microsoft: *"Azure Cost Management doesn't show consumption against Capacity Packs."* Credits drawn from a capacity pack never reach this import.
- **A pre-purchase plan (P3) appears as a purchase, not spread over usage.** This import reads *actual* cost, which shows a P3 when it is charged — once if paid up front, otherwise monthly. Only Cost Management's *amortized* view distributes it over the credits consumed, so while a P3 covers your usage, daily figures here understate what that usage consumed.
- **Tenant-wide.** Azure has no per-user attribution, and this import never adds any. Per-person Copilot credit consumption is a separate source: Microsoft Graph's beta cost-management API, also shown in the **Microsoft 365 admin center → Copilot → Cost Management**. The optional [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection) collects it and [Copilot spend](Copilot%20Spend) reports it, separately from these Azure costs and never added to them.
- The Copilot Adoption **Cowork** tab does not use this data. Its Copilot Credits block comes from the Copilot Studio credits import, and is labelled as the shared pool.

---

## Verifying it works

Every run writes a row to `dbo.agent_cost_import_log`, whether it succeeded or not. This exists because several failure modes otherwise look identical to "there was nothing to import".

```sql
SELECT TOP 20 import_name, imported_utc, window_from, window_to, rows_read, rows_saved, error
FROM dbo.agent_cost_import_log
ORDER BY imported_utc DESC;
```

| `import_name` | What it covers |
|---|---|
| `CopilotStudioCredits` | Per-agent credit consumption |
| `CopilotStudioUserCredits` | Per-person credit consumption |
| `CopilotStudioCapacity` | Tenant entitlement / remaining capacity snapshot |
| `AzureCostManagement` | Daily Azure spend |

A healthy row has an empty `error`. `rows_read = 0` with an empty `error` means the import treated Microsoft's answer as empty — usually a filter that matches nothing, or genuinely no spend in the window. It does not prove there was none: the Copilot Studio imports don't tell an empty answer from a malformed one, and nor did the Azure import before 1859. **Since Stable 1859** ([PR #812](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/812)), the Azure import does. Only Microsoft's documented empty answers, a `204 No Content` to the first request or a result whose `rows` array is empty, count as no spend. A blank success, a result without its `columns` or `rows` array, or rows without a usage date fail that scope for the cycle with an error such as *Azure Cost Management returned a query result without its 'rows' array … Nothing was stored or removed for this scope*, and the next cycle retries it. If you expected spend, check the filter and query Cost Management directly for the same scope and dates. For the Azure import, `rows_saved` counts rows written: rows in the refresh window that the new result no longer contains — after narrowing the filter, for example — are removed, and that removal is not counted in the log.

What the Azure import stored, including the Cowork split when you group by the tag:

```sql
SELECT usage_date, service_name, meter_name, tag_key, tag_value, currency,
       SUM(cost) AS cost, SUM(quantity) AS credits, MAX(CAST(is_estimated AS int)) AS any_estimate
FROM dbo.azure_cost_daily
GROUP BY usage_date, service_name, meter_name, tag_key, tag_value, currency
ORDER BY usage_date DESC, cost DESC;
```

The **Agent costs** page surfaces the same information in plain English, and the [Health](Monitoring) page lists which imports are enabled.

> **Testing a new setting today?** An import that has run — even one that was refused — waits `AzureCostIntervalHours` / `CopilotStudioCreditsIntervalHours` (24 by default) before running again. Set the interval to `1` while you test, then put it back. An import that failed *transiently* (a timeout, a throttle) is not counted as having run, so it is retried before the interval is up:
>
> - **Azure costs** are retried on the next cycle. Once the import has kept failing for an hour, it is retried hourly instead.
> - **Copilot Studio credits** are retried after a back-off of up to an hour (never longer than the interval), because a retry repeats the per-person reads. On the retry, days whose per-agent figures were already stored in full are not read again.
>
> The per-agent figures are worked out from the per-person reads. If the per-person read fails, the per-agent figures fail for that run too, and both log rows record the error. If the per-person read succeeds and the per-agent read fails later, the per-person figures are kept.

---

## Troubleshooting

### "Caller is not an authorized app"

The text alone does not identify the failing permission. Check the **route/import name and identity**:
capacity uses the runtime service principal and its Power Platform Reader role; consumption uses the
connected administrator, consent and billing access. A 401/403 does not prove that a previously verified
role assignment is missing. See [connection troubleshooting](Agent%20Costs%20Billing%20Connection#connection-setup-troubleshooting).

### Consumption is not importing / no per-person figures

Per-agent and per-person figures both come from the delegated per-person reads, so both need a connected billing administrator. With none connected the portal shows "connection required" and the capacity figures still import. If a connection exists, check the `CopilotStudioCredits` and `CopilotStudioUserCredits` rows in `agent_cost_import_log` for the reason; a refusal means reconnecting (see above).

### The Azure import is enabled but nothing appears

In order of likelihood:

1. `AzureCostScopes` is not set. The import log will say so explicitly.
2. The service principal lacks `Cost Management Reader` on the scope. The import log names the role.
3. The meter filter matches nothing. **A filter that matches nothing is indistinguishable from having no spend**, so the page and the log both call this out. Clear `AzureCostMeterFilterValues`, re-run, and see what actually comes back.
4. For EA enrollments, the *"AO view charges"* policy is disabled.

### Azure figures keep changing

Expected. Azure re-estimates an open billing period several times a day and only finalises it a few days after the period ends. The portal marks such rows **"Estimate — can still change"**, and the import keeps re-reading them until the period closes, at which point they become **"Final — billing period closed"**.

> The import treats billing periods as calendar months, which is correct for EA and Microsoft Customer Agreement billing. A pay-as-you-go (MOSP) subscription bills on its sign-up anniversary instead, so on those the estimate/final label can change a few days before or after the real period close.

### The Azure import fails with HTTP 429 (throttled)

Cost Management throttles per scope and per tenant. It tells callers how long to wait in its own `x-ms-ratelimit-microsoft.costmanagement-*-retry-after` / `x-ms-ratelimit-microsoft.consumption-retry-after` headers rather than the standard `Retry-After`. Up to and including build 1838 the import read only the standard header, so a throttled scope retried every few seconds and gave up. A throttled run is not counted as having run, so the next importer cycle tries again **whatever `AzureCostIntervalHours` says** — raising the interval does not stop a throttle loop. Stable 1852 honours those retry-after headers. On an affected build, reduce what each run asks for (filter to `Microsoft Copilot Studio`, and fewer scopes), make sure the interval is not `0`, and if the 429s continue, turn the **Azure costs** import off until they stop.

### An import stopped retrying

A persistent refusal backs off to the normal interval; repeatedly restarting cannot fix consent or billing access. In 1852, reconnecting changes the credit cadence generation so the next importer cycle can retry. For a manual retry, delete only the **current generation's** `ImportSchedule` / `CopilotStudioCreditsLastImported_<generation>` row (the legacy unsuffixed row applies only when there is no connection history). Azure costs still use `AzureCostLastImported`. Restarting does **not** clear persisted Table state.

---

[Return to Agent Costs](Agent%20Costs) · [All topics in this guide](Agent%20Costs#guide-topics)

[Previous: Agent Costs Import Configuration](Agent%20Costs%20Import%20Configuration)
