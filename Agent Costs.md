# Agent costs

Reports what Microsoft charges you for **Copilot Studio agents**, and what agent workloads cost in **Azure**. Both imports are optional and off by default.

Two separate things are imported, from two different Microsoft APIs:

| Import | Source | Answers |
|---|---|---|
| **Copilot Studio credits** | Power Platform licensing API | Which agent burned Copilot Credits, on which day, doing what — and, where Microsoft reports it, which person |
| **Azure costs** | Microsoft Cost Management | Daily Azure spend for the subscriptions and meters you point it at |

Once imported, both appear on the **Agent costs** page in the portal (Insights → Agent costs).

---

## What this can and cannot tell you

Read this before promising anyone a chargeback report.

| Question | Answer |
|---|---|
| Which agent cost the most? | **Yes.** Per agent, per environment, per day. |
| What was it charged *for*? | **Yes.** Billing feature, AI model, tool invoked, knowledge source, channel. |
| Which *person* spent Copilot Studio credits? | **Yes, with a connected billing administrator.** These are Microsoft's own figures; nothing is estimated or shared out. People are shown **by name (UPN)** — see the note below. |
| Which *person* caused an Azure charge? | **No, and this can never be added.** Azure bills by resource. No Azure billing report — including the full cost export — records who caused a charge. |
| What did Microsoft Cowork cost? | **Probably not here.** See [Microsoft Cowork](#microsoft-cowork) below. |

> **Per-agent figures are derived from the per-person data.** They cover only consumption Microsoft attributes to a person; the capacity tile's tenant total is authoritative. See [Connect a billing administrator](#connect-a-billing-administrator).

> **People are matched to your directory automatically.** Microsoft's per-user report identifies each person by their Entra object ID (a GUID). The importer matches that against the object ID it already stores for every user it has imported, so the report shows the person's user principal name. Anyone it cannot match — most often somebody deleted from the directory, or created since the last user import — is shown as **"Unresolved user"** with the raw GUID, and **their credits are still counted**. Unresolved people are retried automatically on later import cycles, so a new starter normally resolves on the next run without you doing anything. Name resolution uses the **same Graph permission the user import already holds** — it needs no extra grant. To identify a GUID yourself, look it up in **Microsoft Entra ID → Users → search by Object ID**.
> **The per-agent "people" counts cannot be added up.** Microsoft reports a distinct-user *count* per billed line. The same person appears under every agent they used, so summing those counts would report more users than you employ. The portal only ever shows the maximum, labelled "busiest slice".

---

## Prerequisites

Both imports use the **runtime** app registration you already created ([App registrations setup](App%20Registrations%20Setup)). Azure costs use its application identity. Copilot Studio consumption can use either that identity, where the tenant supports it, or a connected billing administrator. These extra grants are not made automatically by the installer:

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
- **API volume:** about *window days (default 7) × daily active Copilot Studio users* calls per daily cycle
  (10,000 daily users is roughly 70,000 calls), at bounded concurrency with automatic throttle retry.
- Per-agent figures are tenant-wide; per-person rows follow your user-group filter.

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

3. For an **EA enrollment**, also make sure the *"AO view charges"* policy is enabled, or the subscription-scoped queries return nothing.

4. Set `AzureCostScopes` (below) and restart the web-job.

If the service principal is not authorised you will see the import log entry name the `Cost Management Reader` role explicitly.

---

## Turning the imports on

Tick these in the installer, on the **Targets** page:

- **Copilot Studio credits (per agent and per person — needs extra role)**
- **Azure costs (needs AzureCostScopes app setting)**

Both are off by default, and neither does anything until the matching permission above is in place.

## Application settings

Set these on the **App Service** (Configuration → Application settings). None are required except `AzureCostScopes`, which the Azure import will not run without.

| Setting | Default | What it does |
|---|---|---|
| `CopilotStudioCreditsIntervalHours` | `24` | Minimum hours between Copilot Studio credit imports. `0` runs every cycle. |
| `CopilotStudioCreditsTrailingWindowDays` | `7` | How many days back to re-read each run, so restated usage days are corrected. Capped at 180 — the import makes at least one request **per day** in the window. |
| `AzureCostScopes` | *(none)* | **Required for the Azure import.** Semicolon-separated Cost Management scopes. |
| `AzureCostMeterFilterValues` | *(none)* | Semicolon-separated values to filter to. **Empty means import every meter at the scope** — see below. |
| `AzureCostMeterFilterDimension` | `ServiceName` | Which dimension the filter matches. `MeterCategory` and `Meter` are the other sensible choices. |
| `AzureCostGroupBy` | `ResourceId;Meter` | Which two dimensions to group by. **Cost Management allows a maximum of two** — more are ignored. |
| `AzureCostTrailingWindowDays` | `5` | Minimum days back to re-read. The import automatically reaches further when an older billing period is still open. |
| `AzureCostIntervalHours` | `24` | Minimum hours between Azure cost imports. |

### Finding the right meter filter

Leave `AzureCostMeterFilterValues` empty for the first run. The import then brings back **every meter at the scope** — including your ordinary infrastructure spend, which will look odd on a page titled "Agent costs". That is deliberate: it is how you discover what your own agent spend is actually called.

Look at the Azure breakdown on the Agent costs page, identify the service or meter you care about, then set the filter and let the next run replace the data.

> The import **replaces** each scope and window on every run, so narrowing the filter automatically removes the rows that no longer match. You do not need to clear the table by hand.

### About `AzureCostGroupBy`

Cost Management permits only **two** group-by clauses per query. Whichever dimensions you do not group by are simply not returned, and the portal will not offer them as a breakdown option.

The default `ResourceId;Meter` is chosen because a resource ID contains the subscription and resource group, so two groupings still yield four usable dimensions. Choosing `ServiceName;Meter` instead gives you service-level reporting but loses per-resource detail.

---

## Microsoft Cowork

Cowork is **not** billed through an Azure meter. Microsoft's own documentation routes it elsewhere:

> *"Looking for information on Copilot Cowork or Work IQ API billing? These services are managed through the Microsoft admin center."*
> — [Meters for Microsoft Copilot Pay-as-You-Go Services](https://learn.microsoft.com/en-us/microsoft-365/copilot/pay-as-you-go/meters)

Cowork consumes **Copilot Credits**, managed under **Microsoft 365 admin center → Copilot → Cost Management**. That report *is* per user, but at the time of writing it is available only in the admin centre UI and as a manual CSV export — there is **no public API**, so this product cannot import it.

If Microsoft later publishes an Azure meter for Cowork, the Azure cost import will pick it up as soon as you add it to `AzureCostMeterFilterValues` — no product update needed.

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

A healthy row has an empty `error`. `rows_read = 0` with an empty `error` is a *successful* import that genuinely found nothing.

The **Agent costs** page surfaces the same information in plain English, and the [Health](Monitoring) page lists which imports are enabled.

---

## Troubleshooting

### "Caller is not an authorized app"

The runtime service principal has a valid token but has not been authorised inside Power Platform. See [Configuring Power Platform access](#configuring-power-platform-access). This is by far the most common cause of an empty Copilot Studio credit report.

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

### An import stopped retrying

If an import is *refused* (a permissions problem), it backs off to its normal interval instead of re-asking Microsoft every cycle — retrying cannot fix a missing role assignment. Fix the permission and the next scheduled run picks it up. To force it sooner, delete the Redis key `CopilotStudioCreditsLastImported` or `AzureCostLastImported`; restarting the web-job does **not** clear them, because they are stored in Redis.

---

## Related

**The Copilot section**

- [Copilot analytics](Copilot) — what Copilot data is collected, and when
- [Copilot Adoption Tool](Copilot%20Adoption%20Tool) — who is paying for a licence they don't use, and who should have one
- [Copilot Adoption – User Guide](Copilot%20Adoption%20User%20Guide) — the practical how-to

**Elsewhere**

- [App registrations setup](App%20Registrations%20Setup)
- [Security & permissions model](Security%20Model)
- [Configuration reference](Configuration%20Reference)
- [Database schema](Database%20Schema)
