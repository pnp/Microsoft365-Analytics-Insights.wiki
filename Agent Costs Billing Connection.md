[Agent Costs](Agent%20Costs) → **Agent Costs Billing Connection**

### Connect a billing administrator

![Released billing connection page with local synthetic status and consent guidance](media/portal-billing-connection.png)

*The capture illustrates the released UI, not a completed consent flow, stored credential or retrieved consumption.*

**How it works.** Microsoft's Copilot Credit usage reports, which builds with the usage reports import
([#914](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/914)) read, accept only a signed-in
administrator's (delegated) token - application-only tokens aren't supported
([Microsoft Learn](https://learn.microsoft.com/power-platform/admin/programmability-tutorial-download-copilot-credit-usage-reports)).
So:

- **Consumption needs a connected billing administrator** (this section), who must be a **Global
  Administrator, Power Platform Administrator or Dynamics 365 Administrator**. Each daily run asks Microsoft
  for a *Daily* `FeatureDetailsPerResource` report of the trailing window ending yesterday (UTC). Microsoft
  takes a few minutes to generate it, so the importer doesn't wait: it records the pending report, carries on
  with the other imports, checks the report again on a later cycle once Microsoft's `Retry-After` has passed,
  and then downloads it and **replaces** the stored figures of each day it has rows for (a day it has no rows for
  keeps what was stored, so an empty report changes nothing). A whole run is a handful of requests
  (request, check, download, and a re-check while the report is still being generated) - not one request per
  person or per day.
- **The figures are per agent, environment, day and billing feature.** The report has no person, so there is no
  per-person Copilot Studio figure. Microsoft also splits each agent's usage by channel, model, tool and
  knowledge source; that split is summed, not stored.
- **Capacity works app-only** and is imported with or without a connection. With no connection the
  importer makes no consumption calls and the portal shows an informational "connection required" message,
  not an error.
- **Limits.** Microsoft labels the API a **public preview**, not supported in sovereign clouds, and keeps
  **30 days** of report history, so `CopilotStudioCreditsTrailingWindowDays` defaults to, and is capped at, **28** (the
  window verified against the live service; Microsoft doesn't say whether a start date exactly 30 days back is accepted). Its
  service-protection limits apply to the **whole tenant**: if Microsoft answers *429 Too Many Requests*, no
  report was started and the importer waits at least as long as Microsoft asks before requesting another. A
  report that isn't ready after 12 hours is abandoned, and a failed report is never resumed; either way a new
  one is requested on a later run.

> **Stable 1861 and earlier** read the Entitlement Insight per-person routes instead
> (`/licensing/entitlements/MCSMessages/users`), one request per person with consumption per day. Microsoft
> has marked those routes deprecated. On our test tenant they now refuse every identity we tried (HTTP 403),
> including accounts with the Power Platform Administrator role and Microsoft's own Azure CLI, and other
> customers report the same refusal on a related route, so expect consumption to stop importing on those
> builds whatever the account's roles. See the [status note](Agent%20Costs#copilot-studio-consumption-status).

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
   Under **Delegated permissions**, configure read-only access to Copilot Studio licensing reports,
   then **Grant admin consent for your organization**. Microsoft documents the OAuth and administrator
   requirements for the report, but its public reference does not identify a granular licensing-report
   scope. If the appropriate consent is unclear, confirm it with Microsoft rather than substituting
   write access, application permissions or a similarly named legacy resource.
   `EnvironmentManagement.Environments.Read` (Read Environments) is optional; the usage import still works
   without friendly environment names.
   The flow requests `https://api.powerplatform.com/.default` and `openid profile offline_access`:
   `.default` uses the configured delegated permissions; it is not itself a permission to add.
   The connection's probe checks actual report access; configuring a resource does not guarantee that access.
   See [Microsoft's authentication setup](https://learn.microsoft.com/power-platform/admin/programmability-authentication-v2)
   and [Generate Licensing Report](https://learn.microsoft.com/rest/api/power-platform/copilotstudio/licensing-reports/generate-licensing-report).
3. Configure the existing `Storage` connection string and Table service access for both portal and
   importer. The runtime identity needs **Storage Table Data Contributor** when using Entra authentication.
4. Sign in to the portal with **Portal.Administration**, using an account that is a **Global Administrator,
   Power Platform Administrator or Dynamics 365 Administrator** - Microsoft's usage reports accept no other. Open
   **Administration > Copilot Studio billing connection** and click **Connect or reconnect an administrator**,
   signing in with the **same account**. Before saving, the portal asks Microsoft for the smallest usage report
   there is (one day, summarised; it is never downloaded) and saves the connection only if Microsoft accepts the
   request. A failed attempt leaves any previous connection in place.
5. Make sure **Copilot Studio credits** is switched on in the installer. After a new connection, the next
   scheduled importer run requests a report, and its figures appear a cycle or two later, once Microsoft has
   generated it - you don't have to wait until the next day.

> **Upgrading to a build with the usage reports import?** You don't need to reconnect. A connection made by an
> earlier build keeps working with the same delegated permissions, and the **Microsoft is refusing Copilot Studio
> usage reads** status that 1861 showed is ignored and cleared automatically. Reconnect only if the page says
> **Reconnect needed**, or if the connected account is not a Global, Power Platform or Dynamics 365
> Administrator. The first report is requested when the next daily import is due, which can be up to 24 hours
> after the last refused attempt; reconnecting, or deleting the current `CopilotStudioCreditsLastImported_<generation>`
> row described below, makes it happen on the next cycle.

The deployment shares one connection, not one per reader. Its MSAL token cache is encrypted and
authenticated in **AnalyticsState / AgentCostDelegatedAuth**, using the runtime secret or certificate.
Tokens never appear on the status page or in its API responses. There is no SQL/config-schema change,
no browser-only connection and no in-memory credential fallback when Storage is absent or unavailable.

**Reconnect needed** means renewal or delegated access was refused (HTTP 401, or a token refresh Microsoft
refused): check account access, consent, refresh expiry/revocation and Conditional Access, then reconnect.
Transient token/Storage failures preserve the connection. Changing the runtime encryption credential can
require reconnection. **Administrator role required** (builds with the usage reports import) means Microsoft
accepted the sign-in but refused the usage report (HTTP 403) because the account is not a Global, Power Platform
or Dynamics 365 Administrator: give it one of those roles - the status clears after the next report Microsoft
accepts - or reconnect with an account that has one. The flow does not bypass policies that require another
interactive sign-in.

**Disconnect** stops consumption imports (the portal shows "connection required"); it does not
revoke Entra consent, remove imported figures or cancel an already-running import. Azure Cost Management
and the Copilot Studio **capacity** read remain app-only throughout.

State addresses are stable: `Connection` holds the current generation; `Cache_<generation>` and
`Error_<generation>` belong to it and expire 90 days after their last write; `AdminRoleRequired_<generation>`
records the administrator-role refusal. A `RouteRefused_<generation>` row written by 1861 is ignored and
deleted by builds with the usage reports import. An old refresh cannot replace the active generation after
disconnect/reconnect. Restrict the partition and its backups as credentials. In **ImportSchedule**,
connected/previously-connected deployments use `CopilotStudioCreditsLastImported_<generation>`; the original
`CopilotStudioCreditsLastImported` key remains for deployments with no connection history.
`CopilotStudioCreditsReportOperation_<generation>` holds the usage report being generated (where to check it,
the days it covers and when to check next); delete it to make the next due run request a new report.
`AzureCostLastImported` is unchanged. Clear the matching current credit stamp to force a retry.

This requires upgrading to a build with the connection page and configuring/authorizing it afterwards.
Synthetic tests validate the flow; access for a particular deployment still needs its own administrator's
successful connection and subsequent importer run.

### Connection setup troubleshooting

| Error / symptom | Meaning | Action |
|---|---|---|
| **AADSTS650057: Invalid resource** for `https://api.powerplatform.com` | The runtime app has not configured that API as a requested resource. The service principal's Power Platform Reader role is a separate grant. | Add the delegated permissions and grant admin consent in step 2, then start a fresh Connect attempt. |
| **AADSTS50011: redirect URI does not match** | The callback sent by this instance is not registered on the runtime app. A hosted callback does not configure a local development callback. | Add the exact URI shown in the error under **Authentication → Web**. Check scheme, host, local port, path and configured `WebAppURL`; retain the other callbacks. If a hosted instance sends localhost, correct that instance's `WebAppURL` instead of authorizing localhost for it. Retry Connect. |
| Consent required / administrator approval required | The API permissions exist but the required consent has not been granted. | Have an authorized Entra administrator grant consent; reconnect after the change. |
| Account mismatch / access refused | The selected billing account differs from the portal administrator or lacks portal Administration. | Sign in and connect with the same authorized account. |
| **The account signed in, but Microsoft refused its Copilot Credit usage report request (HTTP 403)** | Builds with the usage reports import: the account is not a Global, Power Platform or Dynamics 365 Administrator. | Give the account one of those roles, or connect with an account that has one. Do not grant write roles to the runtime app. The previous connection is preserved. |
| **Microsoft's service protection is turning down usage report requests (HTTP 429)** | Microsoft's tenant-wide limits refused the check; no report was started. Nothing is wrong with the account. | Wait a while, then try again. The previous connection is preserved. |
| **Copilot Credit usage reports aren't available for this tenant (HTTP 404)** | Microsoft says licensing reports aren't offered to the tenant (the API is in preview and not in sovereign clouds). | Nothing in this product can change that; consumption can't be imported until Microsoft offers the reports. Capacity and Azure costs still work. |
| **Microsoft refused the Copilot Studio usage request (HTTP 403)** (Stable 1861) | 1861 checks a per-person route that Microsoft has marked deprecated; where it was tested, it refuses every identity. | No role or reconnect fixes it on 1861. Upgrade to a build with the usage reports import. |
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

These are [Microsoft-published built-in role definition IDs](https://learn.microsoft.com/en-us/power-platform/admin/security/role-based-access-control#built-in-power-platform-roles), not tenant-specific application or role-assignment IDs. Keep the reader role ID as written; substitute only your own tenant and enterprise application object IDs.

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
verified Reader assignment whose consumption requests are refused. Consumption needs the delegated connection
above whatever the runtime app's roles: Microsoft's usage reports don't accept application tokens.

Historically, *"Caller is not an authorized app"* is the message this registration mechanism produces
when it is missing. The text alone cannot distinguish that from endpoint-specific access refusal:
keep request/correlation evidence privately for Microsoft support rather than broadening privileges blindly.

### Then

Check `dbo.agent_cost_import_log` after the next due `Office365ActivityImporter` run. A successful
connection/disconnect permits a retry on the next cycle. App-only role changes alone do not clear a
previous daily refusal stamp; clear the matching `ImportSchedule` key described above to force a retry.

---

[Return to Agent Costs](Agent%20Costs) · [All topics in this guide](Agent%20Costs#guide-topics)

[Previous: Agent Costs Power Platform Access](Agent%20Costs%20Power%20Platform%20Access) · [Next: Agent Costs Import Configuration](Agent%20Costs%20Import%20Configuration)
