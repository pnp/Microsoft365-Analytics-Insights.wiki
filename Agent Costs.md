# Agent costs

Reports what Microsoft charges you for **Copilot Studio agents**, and what agent workloads cost in **Azure**. Both imports are optional and off by default.

> **Release status:** the delegated consumption connection below is in the **upcoming .NET Framework release after Stable build 1850**, not a published build. Older releases attempt app-only consumption; do not use their refusal as proof that a Reader role was never assigned. Capacity and Azure costs remain separate app-only paths.

Two separate things are imported, from two different Microsoft APIs:

| Import | Source | Answers |
|---|---|---|
| **Copilot Studio credits** | Power Platform licensing API | Which agent burned Copilot Credits, on which day, doing what — and, where Microsoft reports it, which person |
| **Azure costs** | Microsoft Cost Management | Daily Azure spend for the subscriptions and meters you point it at |

Once imported, both appear on the **Agent costs** page in the portal (Insights → Agent costs).

For guided setup, including manual application settings, finding the correct enterprise application Object ID and a rerunnable role-assignment script, see [Agent costs setup](Agent%20Costs%20Setup).

---

## What this can and cannot tell you

Read this before promising anyone a chargeback report.

| Question | Answer |
|---|---|
| Which agent cost the most? | **Yes.** Per agent, per environment, per day. |
| What was it charged *for*? | **The billing feature only** (for example *Generative answer*), and the harness that implies. Microsoft's licensing API does not report the AI model, tool, knowledge source or channel, so the portal does not offer them. |
| Which *person* spent Copilot Studio credits? | **Upcoming release: with a connected billing administrator and See PII for the reader.** These are Microsoft's attributed figures, not an allocation of unattributed credits. The page resolves people to their imported UPN where possible. |
| Which *person* caused an Azure charge? | **No, and this can never be added.** Azure bills by resource. No Azure billing report — including the full cost export — records who caused a charge. |
| What did Microsoft Cowork cost? | **Pay-as-you-go spend only, and only once you separate it.** Microsoft documents that Cowork, Copilot Studio and Work IQ API consumption all appear under the one `Microsoft Copilot Studio` service. See [Microsoft Cowork](#microsoft-cowork) below. |

> **Per-agent figures are derived from the per-person data.** They cover only consumption Microsoft attributes to a person; the capacity tile's tenant total is authoritative. See [Connect a billing administrator](#connect-a-billing-administrator).

> **People are matched to your directory automatically.** Microsoft's per-user report identifies each person by their Entra object ID (a GUID). The importer matches that against the object ID it already stores for every user it has imported, so the report shows the person's user principal name. Anyone it cannot match — most often somebody deleted from the directory, or created since the last user import — is shown as **"Unresolved user"** with the raw GUID, and **their credits are still counted**. Unresolved people are retried automatically on later import cycles, so a new starter normally resolves on the next run without you doing anything. Name resolution uses the **same Graph permission the user import already holds** — it needs no extra grant. To identify a GUID yourself, look it up in **Microsoft Entra ID → Users → search by Object ID**.
> **The per-agent "people" counts cannot be added up.** In the upcoming import, distinct contributing people are counted per stored agent/day/billing slice. The same person can contribute to several slices or days. The portal shows the maximum, labelled **busiest slice**, not a unique-person count for the whole period.

---

## Prerequisites

Both imports use the **runtime** app registration you already created ([App registrations setup](App%20Registrations%20Setup)). Azure costs and Copilot Studio capacity use application authentication. In the upcoming build, **all consumption reads require the connected billing administrator; there is no app-only consumption fallback**. The installer does not make these extra grants or consent on your behalf:

| Import | Extra grant needed | Who can grant it |
|---|---|---|
| Copilot Studio credits | Consumption: runtime app's Power Platform API consent and a connected administrator with billing access. Capacity: Power Platform Reader for the runtime service principal (app-only) | Power Platform / Entra administrator |
| Azure costs | `Cost Management Reader` on each scope you want to read | Owner / User Access Administrator on that scope (or a billing admin for EA/MCA) |

---

## Configuring Power Platform access

An Entra token is not proof of permission to a licensing endpoint. Power Platform has its own role checks, and the capacity, per-agent consumption and per-user consumption routes can accept different identity types.

A refusal can include:

```json
{"code":"ForbiddenAccess","message":"Caller is not an authorized app. Tenant '<your-tenant-id>'."}
```

For app-only access, **Option A** below is the least-privilege starting point, and it is only needed for the **capacity** read: Microsoft refuses app-only access to every consumption route, so consumption needs the connected administrator below. Do not repeatedly recreate assignments or grant broader roles just because a consumption request returns 403.

### Connect a billing administrator

**How it works.** Microsoft restricted the tenant-wide per-agent consumption route to its own clients
([Power CAT issue](https://github.com/microsoft/Power-CAT-Copilot-Studio-Kit/issues/855)), and it refuses the
runtime app's app-only identity on every consumption route. So:

- **Consumption needs a connected billing administrator** (this section). The importer reads each day's
  per-person consumption, then each active person's per-agent consumption, and adds those up per agent.
  The per-agent "people" figure is the number of distinct people contributing.
- **Capacity works app-only** and is imported with or without a connection. With no connection the
  importer makes no consumption calls and the portal shows an informational "connection required" message,
  not an error.
- **Caveat:** per-agent figures cover only consumption Microsoft attributes to a person. Anything it does not
  attribute to a user is not visible through any permitted API; the capacity tile's tenant total remains authoritative.
- **API volume:** one daily user-list read plus paging, then at least one resource read per active
  user-day. The default seven-day window is roughly **70,000 resource calls for 10,000 daily active
  users**, or **1.4 million if all 200,000 users were active every day**, before extra pages and retries.
  These are synthetic planning examples, not tenant measurements. Concurrency is bounded at **six**;
  each paginated read has a **500-page** safety ceiling. This is a bound on concurrency/paging, **not**
  a 500-call tenant budget. Keep the normal **24-hour cadence**, start with the smallest useful trailing
  window, and monitor cycle completion and throttling before expanding. Raising the trailing window
  (maximum 180 days), or setting the interval to zero, multiplies the API load.
- Per-agent figures are tenant-wide; per-person rows follow your user-group filter.

`UserGroupsFilter` narrows **stored per-person rows**, not these tenant-wide billing reads: it is not
an API-volume control for this import. This differs from the scoped prompt-history import.

Connecting requires **Administration → Copilot Studio billing connection**:
1. Open **Microsoft Entra ID → App registrations → your runtime app → Authentication → Add a platform → Web**
   (or add a URI to its existing Web platform). Register `https://<portal-host>/signin-agent-costs`.
   The callback is the configured **WebAppURL**, without its trailing slash, plus `/signin-agent-costs`.
   Register a separate callback for each hosted slot or local instance you use. For a synthetic local
   example with `WebAppURL=https://localhost:44400/`, add `https://localhost:44400/signin-agent-costs`.
   Copy the actual local callback from the error/request rather than copying this example's port.
   Keep the existing portal and Teams callbacks. This is a **Web** callback, not SPA or mobile/desktop.
   Do not include a hash route, query string or trailing slash after `signin-agent-costs`.
2. Open **API permissions → Add a permission → APIs my organization uses** and search by the public
   application ID `8578e004-a5c6-46e7-913e-12f58912df43` (**Power Platform API**).
   Select **Delegated permissions**, add **CopilotStudio.Licenses.Read** (Read Copilot Studio Licenses)
   and **EnvironmentManagement.Environments.Read** (Read Environments), then select
   **Grant admin consent for your organization** and confirm their granted status.
   These are read-only delegated permissions advertised by that API; do not choose application
   permissions or a similarly named legacy resource. If a permission is unavailable in your tenant,
   consult Microsoft rather than substituting a write permission.
   The flow requests `https://api.powerplatform.com/.default` and `openid profile offline_access`:
   `.default` uses the configured delegated permissions; it is not itself a permission to add.
   The entitlement reference does not document a `Licensing.Read` scope. The connection's consumption
   probe checks actual billing access; configuring a resource does not guarantee that access.
   See [Microsoft's authentication setup](https://learn.microsoft.com/power-platform/admin/programmability-authentication-v2)
   and [the endpoint reference](https://learn.microsoft.com/rest/api/power-platform/licensing/entitlement-insight/get-tenant-resources-across-environments).
3. Configure the existing `Storage` connection string and Table service access for both portal and
   importer. The runtime identity needs **Storage Table Data Contributor** when using Entra authentication.
4. Sign in to the portal with **Portal.Administration** and Power Platform Administrator or equivalent
   billing access. Open **Administration > Copilot Studio billing connection** and click **Connect or
   reconnect an administrator**, signing in with the **same account**. Before saving, the portal checks
   that Microsoft lets the account read Copilot Studio usage. A failed attempt leaves any previous
   connection in place.
5. Make sure **Copilot Studio credits** is switched on in the installer. After a new connection, usage is
   imported at the next scheduled importer run - you don't have to wait until the next day.

The deployment shares one connection, not one per reader. Its MSAL token cache is encrypted and
authenticated in **AnalyticsState / AgentCostDelegatedAuth**, using the runtime secret or certificate.
Tokens never appear on the status page or in its API responses. There is no SQL/config-schema change,
no browser-only connection and no in-memory credential fallback when Storage is absent or unavailable.

**Reconnect needed** means renewal or delegated billing access was refused: check account access,
consent, refresh expiry/revocation and Conditional Access, then reconnect. Transient token/Storage
failures preserve the connection. Changing the runtime encryption credential can require reconnection.
An endpoint-specific refusal is reported on the Agent Costs page and asks for a reconnect.
The flow does not bypass policies that require another interactive sign-in.

**Disconnect** stops consumption imports (the portal shows "connection required"); it does not
revoke Entra consent, remove imported figures or cancel an already-running import. Azure Cost Management
and the Copilot Studio **capacity** read remain app-only throughout.

State addresses are stable: `Connection` holds the current generation; `Cache_<generation>` and
`Error_<generation>` belong to it and expire 90 days after their last write. An old refresh cannot
replace the active generation after disconnect/reconnect. Restrict the partition and its backups as
credentials. In **ImportSchedule**, connected/previously-connected deployments use
`CopilotStudioCreditsLastImported_<generation>`; the original `CopilotStudioCreditsLastImported` key
remains for deployments with no connection history. `AzureCostLastImported` is unchanged. Clear the
matching current credit stamp to force a retry.

This requires upgrading to a build with the connection page and configuring/authorizing it afterwards.
Synthetic tests validate the flow; access for a particular deployment still needs its own administrator's
successful connection and subsequent importer run.

### Connection setup troubleshooting

| Error / symptom | Meaning | Action |
|---|---|---|
| **AADSTS650057: Invalid resource** for `https://api.powerplatform.com` | The runtime app has not configured that API as a requested resource. The service principal's Power Platform Reader role is a separate grant. | Add the delegated permissions and grant admin consent in step 2, then start a fresh Connect attempt. |
| **AADSTS50011: redirect URI does not match** | The callback sent by this instance is not registered on the runtime app. A hosted callback does not configure a local development callback. | Add the exact URI shown in the error under **Authentication → Web**. Check scheme, host, local port, path and configured `WebAppURL`; retain the other callbacks. If a hosted instance sends localhost, correct that instance's `WebAppURL` instead of authorizing localhost for it. Retry Connect. |
| Consent required / administrator approval required | The API permissions exist but the required consent has not been granted. | Have an authorized Entra administrator grant consent; reconnect after the change. |
| Account mismatch / access refused | The selected billing account differs from the portal administrator, lacks portal Administration or cannot read consumption. | Sign in and connect with the same authorized account; check its Power Platform billing access. |
| **The account signed in, but Microsoft wouldn't let it read Copilot Studio usage** | The verification request (the per-person `/users` read) returned 401/403. | Check consent on the delegated permissions, the account's Power Platform billing access and Conditional Access; do not grant write/admin roles. The previous connection is preserved. |
| Storage unavailable / reconnect needed | Durable credential storage or token renewal failed. | Check the shared Storage/Table access, runtime encryption credential, consent and Conditional Access. Do not paste tokens into app settings or bypass policy. |

After connecting, refresh the connection status and confirm the next credit import succeeds on the
Health / Agent Costs pages. A successful Entra sign-in alone does not prove billing API access or a
completed import. Neither new callback registration nor delegated permission consent needs a new SQL
migration. Entra registration changes alone do not require redeploying the application.

### Option A — assign a Power Platform role (least privilege, try first)

You need the **Enterprise Application Object ID** of the runtime app — *not* its Application (client) ID. These are different GUIDs and using the wrong one is the most common mistake here.

> Find it in **Microsoft Entra ID → Enterprise applications → [your runtime app] → Object ID**.
> The Object ID under **App registrations** is a *different* value and will not work.

Sign in as a **Power Platform Administrator** (or *Power Platform role-based access control administrator*) and run:

```powershell
Install-Module -Name Az.Accounts     # if you don't already have it

$TenantId              = "<your tenant id>"
$EnterpriseAppObjectId = "<runtime app's ENTERPRISE APPLICATION object id>"

Connect-AzAccount -TenantId $TenantId
$secure = (Get-AzAccessToken -TenantId $TenantId -ResourceUrl "https://api.powerplatform.com/").Token
$token  = [System.Net.NetworkCredential]::new("", $secure).Password

$headers = @{ Authorization = "Bearer $token"; 'Content-Type' = 'application/json' }

$body = @{
    roleDefinitionId  = "c886ad2e-27f7-4874-8381-5849b8d8a090"   # Power Platform reader
    principalObjectId = $EnterpriseAppObjectId
    principalType     = "ApplicationUser"
    scope             = "/tenants/$TenantId"
} | ConvertTo-Json

Invoke-RestMethod -Method Post `
    -Uri "https://api.powerplatform.com/authorization/roleAssignments?api-version=2024-10-01" `
    -Headers $headers -Body $body
```

**Use `Power Platform reader`.** This import only reads. The built-in roles are:

| Role | Role ID | Use for this? |
|---|---|---|
| Power Platform reader | `c886ad2e-27f7-4874-8381-5849b8d8a090` | ✅ Yes — least privilege |
| Power Platform contributor | `ff954d61-a89a-4fbe-ace9-01c367b89f87` | No — grants write |
| Power Platform owner | `0cb07c69-1631-4725-ab35-e59e001c51ea` | No |
| Power Platform RBAC administrator | `95e94555-018c-447b-8691-bdac8e12211e` | No |

Verify it took:

```powershell
(Invoke-RestMethod -Method Get `
    -Uri "https://api.powerplatform.com/authorization/roleAssignments?api-version=2024-10-01" `
    -Headers $headers).value |
  Where-Object { $_.principalObjectId -eq $EnterpriseAppObjectId } |
  Format-Table roleDefinitionId, scope, principalType
```

> ⚠️ **Power Platform RBAC role assignment is a preview feature** at the time of writing. If your tenant does not offer it, use Option B.

### Option B — register as an admin application (legacy)

The older mechanism, still supported, and the one the *"Caller is not an authorized app"* message historically refers to:

```powershell
Install-Module -Name Microsoft.PowerApps.Administration.PowerShell

Add-PowerAppsAccount                                   # sign in as a Power Platform admin
New-PowerAppManagementApp -ApplicationId "<runtime app's APPLICATION (CLIENT) ID>"
```

Note this one takes the **Application (client) ID**, not the Enterprise Application Object ID — the opposite of Option A.

This grants the service principal tenant-wide Power Platform administrative access, which is considerably
broader than `Power Platform reader`. It is historical context, not a recommended remedy for an already
verified Reader assignment whose consumption requests are refused. Prefer the delegated connection above
where an administrator can read those same routes.

Historically, *"Caller is not an authorized app"* is the message this registration mechanism produces
when it is missing. The text alone cannot distinguish that from endpoint-specific access refusal:
keep request/correlation evidence privately for Microsoft support rather than broadening privileges blindly.

### Then

Check `dbo.agent_cost_import_log` after the next due `Office365ActivityImporter` run. A successful
connection/disconnect permits a retry on the next cycle. App-only role changes alone do not clear a
previous daily refusal stamp; clear the matching `ImportSchedule` key described above to force a retry.

---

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
| `CopilotStudioCreditsIntervalHours` | `24` | Minimum hours between Copilot Studio credit imports. `0` runs every cycle. |
| `CopilotStudioCreditsTrailingWindowDays` | `7` | How many days back to re-read each run, so restated usage days are corrected. Capped at 180 — the import makes at least one request **per day** in the window. |
| `AzureCostScopes` | *(none)* | **Required for the Azure import.** Semicolon-separated Cost Management scopes. |
| `AzureCostMeterFilterValues` | *(none)* | Semicolon-separated values to filter to. For Copilot spend use **`Microsoft Copilot Studio`** (see below). **Empty means import every meter at the scope.** |
| `AzureCostMeterFilterDimension` | `ServiceName` | Which dimension the filter matches. `MeterCategory` and `Meter` are the other sensible choices. |
| `AzureCostGroupBy` | `ResourceId;Meter` | Which two dimensions to group by. **Cost Management allows a maximum of two** — more are ignored. An entry `TagKey:<tag name>` groups by a tag instead of a dimension, for example `ResourceId;TagKey:serviceName` — see [Microsoft Cowork](#microsoft-cowork). |
| `AzureCostTrailingWindowDays` | `5` | Minimum days back to re-read. The import automatically reaches further when an older billing period is still open. Raise it (for example to `60`) for a first run that should cover more than the current month. |
| `AzureCostIntervalHours` | `24` | Minimum hours between Azure cost imports. Set it to `1` while testing a new filter or grouping, then set it back. `0` re-runs even a successful import on every cycle, spending the same Cost Management quota each time — avoid leaving it there. (A throttled run is retried on the next cycle at any interval; see [HTTP 429](#the-azure-import-fails-with-http-429-throttled).) |

### Finding the right meter filter

**For Copilot spend, filter on `Microsoft Copilot Studio`.** Microsoft bills Copilot pay-as-you-go consumption to Azure under that service name. The public [Azure Retail Prices API](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Microsoft%20Copilot%20Studio%27) lists its meter **`Pay As You Go Copilot Credit`** (effective 1 September 2025) alongside the older **`Pay As You Go Message`**, which is still listed; filtering on the service rather than the meter catches both. With the default `ServiceName` dimension:

```
AzureCostMeterFilterValues = Microsoft Copilot Studio
```

To find anything else, you can leave `AzureCostMeterFilterValues` empty for one run. The import then brings back **every meter at the scope**, including your ordinary infrastructure spend. Look at the Azure breakdown on the Agent costs page, identify the service or meter you care about, then set the filter and let the next run replace the data.

> ⚠️ **Avoid an unfiltered run on a large subscription or management group.** It is one row per resource, meter and day. Up to and including build 1838, storing a large result gets quadratically slower (measured: 20,000 rows took 167 seconds; 100,000 rows would take roughly an hour), and it runs inside the importer's cycle. A very large result can also exceed the import's 200-page safety limit, in which case nothing is stored and the import retries on the next cycle. The next release stores rows in linear time (20,000 rows in about 28 seconds), but filtering first is still the better habit.

> The import **replaces** each scope's *refresh window* on every run, so narrowing the filter removes the rows in that window that no longer match. The window always covers the current billing month (and the previous one until the 8th), so a change made early in the month rewrites the whole month. Rows older than the window keep the filter they were imported with.

### About `AzureCostGroupBy`

Cost Management permits only **two** group-by clauses per query. Whichever dimensions you do not group by are simply not returned, and the portal will not offer them as a breakdown option.

The default `ResourceId;Meter` is chosen because a resource ID contains the subscription and resource group, so two groupings still yield four usable dimensions. Choosing `ServiceName;Meter` instead gives you service-level reporting but loses per-resource detail. The page only offers a breakdown for a dimension that some stored row has a value for — so the **Service** breakdown needs `ServiceName` as one of the two groupings (filtering on it is not enough), and the **Tag value** breakdown appears only once at least one row carries a tag value.

`TagKey:<tag name>` uses one of the two slots to group by a tag. The query API returns tags **only** when grouped by them. The result is stored in `tag_key` / `tag_value`, and the Agent costs page offers a **Tag value** breakdown. The trade-off is real: with `ResourceId;TagKey:serviceName` the meter is not returned, so `meter_name` is empty for those rows — and the page's summary shows no credit quantity once more than one tag value has spend, because it only totals a quantity when a single meter/tag combination contributes.

> Changing the grouping mid-month is safe for the refresh window, but rows older than it keep the grouping they were imported with. A breakdown across the change will show a **"Not reported"** bucket on whichever dimension the older or newer rows lack.

---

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
- **Tenant-wide.** Azure has no per-user attribution. The per-user Copilot Credits view is in the **Microsoft 365 admin center → Copilot → Cost Management**, as a UI and CSV only, with no public API.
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

A healthy row has an empty `error`. `rows_read = 0` with an empty `error` means the import treated Microsoft's answer as empty — usually a filter that matches nothing, or genuinely no spend in the window. It does not prove there was none: the import does not yet tell an empty answer from a malformed one. If you expected spend, check the filter and query Cost Management directly for the same scope and dates. For the Azure import, `rows_saved` counts rows written: rows in the refresh window that the new result no longer contains — after narrowing the filter, for example — are removed, and that removal is not counted in the log.

What the Azure import stored, including the Cowork split when you group by the tag:

```sql
SELECT usage_date, service_name, meter_name, tag_key, tag_value, currency,
       SUM(cost) AS cost, SUM(quantity) AS credits, MAX(CAST(is_estimated AS int)) AS any_estimate
FROM dbo.azure_cost_daily
GROUP BY usage_date, service_name, meter_name, tag_key, tag_value, currency
ORDER BY usage_date DESC, cost DESC;
```

The **Agent costs** page surfaces the same information in plain English, and the [Health](Monitoring) page lists which imports are enabled.

> **Testing a new setting today?** An import that has run — even one that was refused — waits `AzureCostIntervalHours` / `CopilotStudioCreditsIntervalHours` (24 by default) before running again. Set the interval to `1` while you test, then put it back. An import that failed *transiently* (a timeout, a throttle) is not counted as having run, so it is retried on the next cycle whatever the interval says. The exception is the per-person credits read: it is best-effort and kept out of that decision, so when only it fails, the per-agent figures are recorded as up to date and the per-person read waits for the normal interval.

---

## Troubleshooting

### "Caller is not an authorized app"

The text alone does not identify the failing permission. Check the **route/import name and identity**:
capacity uses the runtime service principal and its Power Platform Reader role; consumption uses the
connected administrator, consent and billing access. A 401/403 does not prove that a previously verified
role assignment is missing. See [connection troubleshooting](#connection-setup-troubleshooting).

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

Cost Management throttles per scope and per tenant. It tells callers how long to wait in its own `x-ms-ratelimit-microsoft.costmanagement-*-retry-after` / `x-ms-ratelimit-microsoft.consumption-retry-after` headers rather than the standard `Retry-After`. Up to and including build 1838 the import read only the standard header, so a throttled scope retried every few seconds and gave up. A throttled run is not counted as having run, so the next importer cycle tries again **whatever `AzureCostIntervalHours` says** — raising the interval does not stop a throttle loop. The next release waits as long as those headers ask. On an affected build, reduce what each run asks for (filter to `Microsoft Copilot Studio`, and fewer scopes), make sure the interval is not `0`, and if the 429s continue, turn the **Azure costs** import off until they stop.

### An import stopped retrying

A persistent refusal backs off to the normal interval; repeatedly restarting cannot fix consent or billing access. In the upcoming release, reconnecting changes the credit cadence generation so the next importer cycle can retry. For a manual retry, delete only the **current generation's** `ImportSchedule` / `CopilotStudioCreditsLastImported_<generation>` row (the legacy unsuffixed row applies only when there is no connection history). Azure costs still use `AzureCostLastImported`. Restarting does **not** clear persisted Table state.

---

## Related

**The Copilot section**

- [Copilot analytics](Copilot) — what Copilot data is collected, and when
- [Copilot Adoption Tool](Copilot%20Adoption%20Tool) — who is paying for a licence they don't use, and who should have one
- [Copilot Adoption – User Guide](Copilot%20Adoption%20User%20Guide) — the practical how-to

**Elsewhere**

- [Agent costs setup](Agent%20Costs%20Setup) — operator checklist, capacity grant and connection verification
- [App registrations setup](App%20Registrations%20Setup)
- [Security & permissions model](Security%20Model)
- [Configuration reference](Configuration%20Reference)
- [Database schema](Database%20Schema)
