# Security & permissions model

A consolidated view of how the solution authenticates, what it can access, and how data is protected. The detailed, step-by-step grants live on [Prerequisites](Prerequisites) and [Deployment Guidance](Deployment%20Guidance); this page explains the model.

## Identities

The solution uses **two Entra ID app registrations** (service principals):

- **Installer** — used only during install/upgrade to create & configure the Azure resources. Needs **Owner** of the resource group + **Reader** on the subscription.
- **Runtime** — used by the running importers to read Microsoft 365 data and access the Azure resources. It is also the app registration people sign in to the web portal with, so the portal's app roles are defined on it (see [below](#who-can-use-the-web-portal)).

See [Prerequisites → Solution service principals](Prerequisites#solution-service-principals).

## What the runtime account can access

Application access and optional delegated connections are separate:

1. **Microsoft Graph & Microsoft 365 API permissions** (application permissions, admin-consented) — read-only access to the workloads you enable. Full list and per-permission reasons: [Prerequisites → Permissions](Prerequisites#permissions).
2. **Azure RBAC roles** — data-plane access to the solution's own Azure resources (Storage, Service Bus, Cognitive). Assigned automatically by the installer on the resource group. Full list: [Prerequisites → Azure RBAC roles](Prerequisites#azure-rbac-roles-data-plane).
3. **Optional agent-cost grants — deliberately NOT made by the installer.** Both of the agent-cost imports need a tenant-wide grant that would be inappropriate to make on your behalf, so both remain inert until an administrator grants them explicitly:
   - **Copilot Studio capacity** — Power Platform Reader at tenant scope for the runtime enterprise application.
   - **Upcoming Copilot Studio consumption** — delegated Power Platform consent and a **durably connected billing administrator**. The same account must hold portal Administration and billing access. There is no app-only consumption fallback; See PII separately gates readers' person-level analytics.
   - **Azure costs** — **`Cost Management Reader`** on each Cost Management scope you want to read. For EA/MCA billing-account scopes this is granted in the billing portal rather than through Azure RBAC.

   Both are read-only. See [Agent costs](Agent%20Costs) for how to grant them and why they are separated out.

All Microsoft 365 access is **read-only** — the solution never writes back to your tenant's workloads.

## Who can use the web portal

Access to the [web portal](Web%20Portal) has three layers, all set in Entra ID on the **runtime** app registration. [Portal permissions](Portal%20Permissions) has the steps.

1. **Sign-in.** Anyone who can sign in sees the aggregate insights. By default that is every account in your directory, guests included; set **Assignment required?** on the enterprise application to limit it to people you assign.
2. **Administration** — the `Portal.Administration` app role. Unlocks the Administration area: service health, configuration, Teams authorisation, user organisations, user import, user scope, the report filter and the Copilot audit backfill. Editing the report filter needs See PII as well.
3. **See PII** — the `Portal.SeePII` app role. Unlocks data about identifiable people: per-person lists, named rankings and their exports, plus the user filter that can narrow figures to a few people.

The two roles are independent: Administration does not imply See PII, so the service can be run by someone who never sees data about an individual. The web app enforces both on every request, from Stable build 1846, unless the `EnforcePortalRoles` app setting is `false`; hiding a control in the browser is not the boundary. The roles control the **portal**, not the database: anyone with direct SQL access can read everything. See [Portal permissions → What this does and does not protect](Portal%20Permissions#what-this-does-and-does-not-protect).

A portal administrator can also set a [report filter](Report%20Filter) that every Insights report applies for everyone, so that, for example, each manager sees only their own organisation. The server enforces it on every report request, and it fails closed. It is not a security boundary while `EnforcePortalRoles` is `false`, because everyone can then switch it off for their own view.

**Upcoming release:** editing **and bypassing** that filter require **Administration AND See PII**. Stable 1850 allows Administration alone to bypass it; the upgrade tightens the check without granting another role.

Normal sign-in asks only for `openid email profile`. Optional Teams connection asks for delegated Graph permissions; the upcoming billing connection separately asks for Power Platform's configured delegated permissions and uses `/signin-agent-costs`. Neither optional consent is required simply to sign in.

Operational administration records can identify the account that connected, changed settings or started a job. That is not a grant to see named individuals' activity: per-person analytics/exports still require See PII. Leadership and prompt-category aggregate suppression is not relaxed by See PII.

## Secrets & Key Vault

- The runtime account's **client secret** is stored in **Key Vault** and read by the importer at run time; it is also present as the `ClientSecret` app setting created by the installer.
- Certificate authentication protects the stored credential in Key Vault, but the runtime **downloads the private key** for use in its process. It is not non-exportable remote signing. Check each Azure adapter's credential requirements before removing `ClientSecret`; the optional prompt backend's RBAC path uses a client-secret credential. See [Certificate authentication](Certificate%20Authentication).
- The runtime account is granted **Get/List secrets** on the vault via a Key Vault **access policy** (not an Azure RBAC role).

## Where delegated Teams tokens are stored

Teams deep analytics stores one delegated refresh token per authorised Team in the solution storage account, in the `AnalyticsState` table under `PartitionKey = TeamsAuth` with the Team id as the row key. These are secrets: anyone who can read that table through storage account keys or Storage Table Data Reader/Contributor can read the stored tokens. Restrict storage account key access and RBAC accordingly.

The signed-in administrator's own portal token is not stored in `AnalyticsState`; it only lives in the encrypted authentication cookie for the web app session.

## Authenticating to Azure services (RBAC-first)

The solution prefers **Entra ID (RBAC) authentication over keys** wherever the service supports it:

| Service | How the runtime authenticates |
|---|---|
| Service Bus | Entra ID RBAC (*Azure Service Bus Data Owner*). **No SAS keys** — works with namespaces that have local/SAS auth disabled. |
| Storage | Connection-string account key when available and shared-key access is allowed; otherwise Entra ID RBAC. The runtime state table (`AnalyticsState`) and the audit-import checkpoint table need *Storage Table Data Contributor*; blob containers (logs, PowerShell SQL extensions and, when it's on, [message tracing](Troubleshooting#message-tracing)) need *Storage Blob Data Contributor*. |
| Cognitive Services | Key, with automatic fallback to Entra ID RBAC (*Cognitive Services User*) when key auth is disabled. |
| Upcoming prompt-categorisation backend | Optional resource key, with 401/403 fallback to runtime client-secret Entra authentication (*Cognitive Services OpenAI User*). Redirects are refused; provisioning does not authorise processing. |
| Key Vault | Entra ID token + a vault access policy (Get/List secrets). |
| SQL Database | **Microsoft Entra ID token auth** when the connection string carries no SQL login — works with servers that have SQL authentication disabled. Falls back to SQL authentication via the `SPOInsightsEntities` connection string. See below. |

### Microsoft Entra ID for Azure SQL

The solution can connect to Azure SQL with Entra ID instead of a SQL login, so the server can have **SQL authentication disabled entirely**.

**Nothing changes for an existing deployment.** The auth method is inferred from the connection string, not from a flag: a token is only used when the string has **no** `User ID`, **no** `Integrated Security`, **no** `Authentication=` keyword, and its data source is `*.database.windows.net`. Every existing deployment's connection string carries a user ID, so this path is inert for them and no action is required on upgrade.

**Turning it on.** Tick **"Use Microsoft Entra ID authentication (recommended) — the SQL login below is deprecated"** on the installer's SQL page. The username/password fields remain (greyed out) and are retained in the saved config as deprecated.

- **Entra-only authentication is set on newly created servers only.** An existing server's administrators and Entra-only setting are **never** modified by the installer — if you point the installer at a pre-existing SQL-auth server, it keeps using the SQL login.
- **Azure allows exactly one Entra administrator per server**, and the **installer** only sets it on a server it creates — it never reconfigures an existing one. It therefore defaults to **the installer's own service principal**, because that is the identity that has to sign in to apply the schema upgrade. **Leave it that way.** Reassigning the administrator to a person replaces that principal and breaks the next schema upgrade; give people data access with the **SQL database users** list instead — see [Give yourself access to query the database](#give-yourself-access-to-query-the-database). If you do configure a different administrator, the installer principal must still be able to sign in, typically by making the administrator a security group that contains it.

**How the App Service and Automation account get access.** Azure SQL has no ARM role that grants data-plane access, so this is a **contained database user**, not an RBAC assignment:

| Principal | Database roles | Why |
|---|---|---|
| App Service (system-assigned managed identity) | `db_datareader`, `db_datawriter`, `db_ddladmin` | `db_ddladmin` is functional, not defensive — the importer's `InsertBatch` creates and drops real `dbo` staging tables at runtime. |
| Automation account (system-assigned managed identity) | `db_owner` | Its runbooks run Ola Hallengren's `IndexOptimize` and create objects in the `profiling` schema. |
| People/groups listed in **Azure Config → SQL database users** | `db_owner` | How humans get to query the data. They are the deployment's own administrators, and read-only would not let them run the shipped reporting procedures. This exists so nobody has to reassign the server's single Entra administrator, which would lock the installer out of future schema upgrades. |

Users are created `WITH SID = 0x…, TYPE = E` rather than `FROM EXTERNAL PROVIDER`, deliberately: the latter makes the SQL server call Microsoft Graph to resolve the name and fails with *"Principal '…' could not be found"* unless the server's identity holds the tenant-wide **Directory Readers** role — a Global-Administrator-only grant the installer cannot assume. Granting is best-effort: a failure logs the manual `CREATE USER` remedy rather than aborting the install.

**Which credential is used.** The runtime prefers the host's **system-assigned managed identity**, detected from `IDENTITY_ENDPOINT`/`MSI_ENDPOINT`, and falls back to the runtime service principal only when no managed identity is present. As elsewhere in this solution, `DefaultAzureCredential` is deliberately **not** used. The Automation runbooks use `Connect-AzAccount -Identity`; the `SQLCredential` automation credential is skipped on the Entra path, because an empty one would make the runbooks take the SQL branch and fail.

### Give yourself access to query the database

**Do this if you want to read the database by hand.** It is not needed for the solution to work.

Azure allows exactly **one** Microsoft Entra administrator per SQL server, and by default the installer makes that administrator **its own service principal** — the identity that has to sign in to apply schema upgrades. Nobody can sign in interactively as a service principal, so on a freshly installed Entra-only server **no person has access to the database**, including the administrator who ran the installer.

Trying to query it — in the Azure portal's Query Editor, SQL Server Management Studio or Azure Data Studio — fails like this:

![The Azure portal Query Editor refusing access to an Entra-only SQL database](media/sql-entra-admin-access-denied.png)

> **The message is misleading.** "Your account … was authenticated successfully, but it doesn't have permission to access this database" reads like a missing database role. It isn't: sign-in genuinely succeeded, and the real cause is that you are not an administrator of the *server*.

**The fix — list the people who need access in the installer.** On the installer's **Azure Config** page, click **SQL database users…**, add each person (or security group), and run the installer again. The installer signs in as the server's Entra administrator and creates a **contained database user** for each one, granted `db_owner`. They can then sign in with their own Entra account from the portal Query Editor, SSMS or Azure Data Studio.

Entries are resolved to an Entra object ID automatically. If the installer's app registrations have no directory-read permission it cannot look a name up, so paste the **Object ID** from the principal's overview blade in the Azure portal into the second column — with it, no directory lookup happens at all.

> ### ⚠️ Do **not** "Set admin" on the SQL server to give yourself access
>
> ![Setting the Microsoft Entra admin on the SQL server in the Azure portal](media/sql-entra-set-admin.png)
>
> This is the obvious-looking route, and it **breaks your next upgrade**. Azure permits only one Entra administrator per server, so assigning yourself *replaces* the installer's service principal. The installer then cannot sign in, and the upgrade aborts with:
>
> ```
> Login failed for user '<token-identified principal>'.
> ```
>
> That error names no principal, so the cause is not obvious from the message. A contained database user — what the **SQL database users** list creates — gives the same query access and leaves the administrator assignment alone.

**If you have already done it**, the installer can repair itself. When SQL rejects its service principal, an interactive installer offers to sign you in: use an account that *is* the server's current Entra administrator, and it creates the contained database user it needs and carries on. The administrator assignment is left exactly as you set it. This only works from the installer UI — a scripted, non-interactive run has nobody to sign in, and fails with the explanation instead. Alternatively, set the installer's service principal back as the server's Entra administrator.

Doing the grant by hand, signed in as the Entra administrator, is the same contained-user statement the installer runs:

```sql
CREATE USER [someone@contoso.com] FROM EXTERNAL PROVIDER;
ALTER ROLE db_owner ADD MEMBER [someone@contoso.com];
```

> `FROM EXTERNAL PROVIDER` needs the SQL server's identity to hold the **Directory Readers** role. If it does not, the statement fails with *"Principal '…' could not be found"* — supply the object ID instead with `CREATE USER [someone@contoso.com] WITH SID = 0x…, TYPE = E`, which needs no directory lookup. This is the same reason the installer uses the `WITH SID` form.

> **Contained users can only be created over an Entra-authenticated connection.** SQL Server rejects `TYPE = E` users created over a SQL login with *"Only connections established with Active Directory accounts can create other Active Directory users"*. That is why the installer applies this list only on a database using Entra ID authentication — and on a SQL-authentication server nobody is locked out anyway, because the SQL administrator login still works.

> **Upgrade trap — the downloaded build must be new enough.** The schema upgrade does not run in the installer's process; it shells out to a separately downloaded control-panel build. A connection string with no SQL login is only usable if that child build can authenticate, so the installer warns explicitly when a token-less connection string meets a build that has no credential support.

## Network security

- **Private endpoints** can lock every PaaS resource to a VNet with public access disabled — see [Private endpoints](Private%20Endpoints).
- The installer can enable the **Key Vault firewall** and the **SQL Server firewall**, allow-listing the installer's IP and the App Service outbound IPs.
- See the [Network & firewall rules](Prerequisites#network--firewall-rules) the installer machine needs.

## Data privacy

- Reporting facts are stored in **your SQL database**; configuration/checkpoints/credentials are also kept in your Storage account. Optional AI enrichments send content to the configured Azure service for processing, and optional anonymous telemetry sends aggregate metadata to its receiver. Review each flow separately; storage location alone does not prove a processing boundary.
- **De-identified (anonymised) usage reports must be turned _off_** in the Microsoft 365 admin center, otherwise activity can't be matched to real users. See [Prerequisites → Tenant & subscription configuration](Prerequisites#tenant--subscription-configuration).
- **Whose data is collected:** `UserGroupsFilter` limits every import to the direct members of named Entra groups; people outside them are left out, or stored as the anonymous Unknown User on calls they share with a member. It is not retroactive, but the web portal's **Administration → User scope** page can purge what was imported earlier about people outside the groups - see [Purging people outside the scope](Web%20Portal#purging-people-outside-the-scope). See [Configuration Reference → Restricting imports to Entra groups](Configuration%20Reference#restricting-imports-to-entra-groups-usergroupsfilter).
- **Content & sentiment:** when Azure AI Language (Cognitive Services) is enabled, Teams chat, page comments, (optional) sent-email bodies **and (optional) Copilot prompts** are scored for sentiment/keywords. This is optional and off unless configured.
- **Anonymous usage telemetry is opt-in**: no tenant/user/content identifiers, but it includes build/import metadata, table sizes/counts and privacy-protected adoption aggregates where enabled. It is not “only the version.” Review [Telemetry Service](Telemetry%20Service).
- **Message tracing**, an optional diagnostic that is off by default, saves verbatim API responses, which can contain personal data, to a blob container in the solution's storage account for as long as it's switched on. See [Troubleshooting → Message tracing and privacy](Troubleshooting#message-tracing-and-privacy).
- What is (and isn't) collected per workload: [What data is collected](Data%20Collection).

### Copilot prompt content

*Applies to the `CopilotInteractionHistory` import, added in Stable build 1807. Off by default.*

There are two independent prompt-enrichment decisions: existing Azure AI Language and upcoming Foundry categorisation.

**With history on, Azure AI Language absent and Foundry categorisation disabled:** default analytics persistence keeps only derived statistics, not prompt/response text. The history endpoint itself returns that text in importer memory; leaving Language unconfigured alone is not sufficient if Foundry is independently opted in.

**With `CopilotInteractionHistory` on and Cognitive Services _also_ configured:**
prompt text is **sent to Azure AI Language** so that a language, a sentiment score and keywords can be extracted. The prompt text itself is still not stored — but the **extracted keywords are**, and a keyword can amount to a whole short prompt. So:

- Prompt content leaves the tenant boundary for analysis.
- A recognisable fragment of it is persisted in `copilot_interaction_keywords` → `keywords`.
- Anyone with access to the Reports page can see the resulting keyword word cloud.

Three controls are worth knowing about:

| Control | Effect |
|---|---|
| Leave Azure AI Language unconfigured **and** Foundry categorisation disabled | No prompt-analysis call to either enrichment service. History statistics remain; Language-only charts are hidden. |
| `UserGroupsFilter` | Scopes the import to named groups. **Without it the import is tenant-wide**, so set it if you intend a pilot. |
| `Clean Data By User StoredProc.sql` | Per-user erasure. It deletes that user's interactions, sessions, watermarks, extracted keywords and usage-report rows. **Re-run the `CREATE OR ALTER` after upgrading** — an older deployed copy predates these tables and will leave the data behind. |

### Upcoming Foundry categorisation

Read [Prompt categories](Prompt%20Categories) before enabling it. The model receives **user prompts only**, not responses, tools or a separate user identity. Prompts may themselves contain PII; this is **not a redaction service**. A configured/provisioned deployment alone is not permission to send them: a valid **durable administrator opt-in** is required, and unreadable/invalid/memory-only config fails closed.

The pipeline stores category/version facts and optional **administrator-authored** Directing/Supervising annotations—no prompt text, model rationale or free-form output. Those annotations are not model-inferred human modes or a Work Trend Index score. The product does not implement O*NET mapping or establish accuracy from a mocked test.

The default cap is 1,000 prompts/cycle (1–10,000 configurable), batches are at most ten with two concurrent requests, and inputs are bounded/truncated. Sampling, refusals, suppression and failed/capped coverage mean this is not a tenant census. Assess model-service processing region/deployment type, abuse-monitoring/retention terms, token costs and your own approved accuracy evaluation separately.

Taxonomy versions are immutable. Discarded prior prompt text means failed/capped prompts are **not automatically retried or recategorised**. Saving disable applies to the next cycle's captured configuration; **pause the Office365ActivityImporter immediately** to halt a current cycle. Submitted requests can still finish at the service.
