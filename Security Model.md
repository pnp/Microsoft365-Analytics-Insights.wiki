<a id="guide-topics"></a>
**In this section:** [SQL Entra Access](SQL%20Entra%20Access)

A consolidated view of how the solution authenticates, what it can access, and how data is protected. The detailed, step-by-step grants live on [Prerequisites](Prerequisites) and [Deployment Guidance](Deployment%20Guidance); this page explains the model.

## Identities

The solution uses **two Entra ID app registrations** (service principals):

- **Installer** — used only during install/upgrade to create & configure the Azure resources. Needs **Owner** of the resource group + **Reader** on the subscription. **Since Stable 1859** ([PR #828](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/828)) it deploys the web app's content through Kudu with its own Microsoft Entra token, which needs `Microsoft.Web/sites/publish/Action` on the web app; Owner (or Contributor) on the resource group includes it. It no longer turns SCM basic authentication back on.
- **Runtime** — used by the running importers to read Microsoft 365 data and access the Azure resources. It is also the app registration people sign in to the web portal with, so the portal's app roles are defined on it (see [below](#who-can-use-the-web-portal)).

See [Prerequisites → Solution service principals](Prerequisites#solution-service-principals).

## What the runtime account can access

Application access and optional delegated connections are separate:

1. **Microsoft Graph & Microsoft 365 API permissions** (application permissions, admin-consented) — read-only access to the workloads you enable. Full list and per-permission reasons: [Prerequisites → Permissions](Prerequisites#permissions).
2. **Azure RBAC roles** — data-plane access to the solution's own Azure resources (Storage, Service Bus, Cognitive). Assigned automatically by the installer. **Since Stable 1859** ([PR #828](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/828)) each is assigned on the one resource the runtime uses, and only **Reader** on the resource group; earlier installers assigned them on the resource group, and a re-run reports those older assignments for you to remove. Full list: [Runtime permissions → Azure RBAC roles](Runtime%20Permissions#azure-rbac-roles-data-plane).
3. **Optional agent-cost grants — deliberately NOT made by the installer.** The agent-cost imports need tenant-wide, billing or Cost Management grants that would be inappropriate to make on your behalf, so they remain inert until an administrator grants them explicitly:
   - **Copilot Studio capacity** — Power Platform Reader at tenant scope for the runtime enterprise application.
   - **Copilot Studio consumption** — delegated Power Platform consent and a **durably connected billing administrator**. The same account must hold portal Administration and billing access. There is no app-only consumption fallback; See PII separately gates readers' person-level analytics.
   - **Azure costs** — **`Cost Management Reader`** on each Cost Management scope you want to read. For EA/MCA billing-account scopes this is granted in the billing portal rather than through Azure RBAC.

   All three are read-only. See [Agent costs](Agent%20Costs) for how to grant them and why they are separated out.

All Microsoft 365 access is **read-only** — the solution never writes back to your tenant's workloads.

## Who can use the web portal

For the [web portal](Web%20Portal), decide **who may sign in** and **which extra permissions each person needs**. [Create the app roles on the runtime registration and assign them on its enterprise application](Portal%20Permissions).

1. **Sign-in.** Anyone who can sign in sees the aggregate insights. By default that includes guests, subject to your directory policies. [Require assignment](Portal%20Permission%20Verification#restrict-who-can-sign-in) to restrict sign-in.
2. **Administration** — the `Portal.Administration` app role. Unlocks the Administration area: service health, configuration, Teams authorisation, user organisations, user import, user scope, the report filter and the Copilot audit backfill. Editing the report filter needs See PII as well.
3. **See PII** — the `Portal.SeePII` app role. Unlocks data about identifiable people: per-person lists, named rankings and their exports, plus the user filter that can narrow figures to a few people.
4. **Conversation Content** — the `Portal.ConversationContent` app role (since Stable 1867). Grants access to [retained Copilot conversations](Portal%20Permissions#copilot-conversations). Sign-in names and searches by person also require See PII. Hiding those names doesn't redact message text. From Stable 1871, [reads are no longer audited by the product](Copilot%20Conversation%20Content#read-permissions-and-auditing).

The three roles are independent. The server checks protected requests, not just the visibility of controls. Keep role enforcement on: [the effect of `EnforcePortalRoles=false` depends on your build](Portal%20Permission%20Verification#switching-enforcement-off-temporarily). Portal roles don't govern [direct SQL or Power BI access](Portal%20Permission%20Verification#what-this-does-and-does-not-protect).

**Cross-site request forgery (CSRF).** The portal's API signs people in with a cookie, which a browser attaches whichever page starts the request. **Since Stable 1859** ([PR #825](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/825)), every API call that can change something (any method but GET, HEAD, OPTIONS and TRACE) must carry `X-Requested-With: XMLHttpRequest` and, when the browser sends `Sec-Fetch-Site`, come from the same origin. Any other call gets a bare `403`, and the action doesn't run. The portal sends the header on every call, so normal use is unaffected, but scripts that change something through the API must send it, and a reverse proxy or Application Gateway in front of the portal must not strip it. Two anonymous endpoints that other systems call are exempt: Microsoft Graph's call-record notifications (`POST api/CallRecordWebhook`) and the AITracker's configuration request from SharePoint pages (`POST api/ImportConfig`).

**Sign out and Connect to Microsoft Teams.** **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #865](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/865)), both accept only a `POST` from the portal's own pages, which the **Sign out** button in the header and the **Connect to Microsoft Teams** button on the **Teams permissions** page send. Before, both were plain links, so a link or an image on any other site could sign an administrator out, or, once consent had been granted, start the Teams connection without a prompt. **A bookmarked or linked `GET /Account/SignOut` or `GET /Account/ConnectTeams` now returns 404**: replace such bookmarks and documentation links with an instruction to use the buttons.

A portal administrator can also set a [report filter](Report%20Filter) that narrows Insights reports, for example to a manager's own organisation. The server enforces it on report requests and fails closed. **It does not limit conversation searches.** While `EnforcePortalRoles` is `false`, everyone can switch the filter off for their own view.

**Since 1852:** editing **and bypassing** that filter require **Administration AND See PII**. 1850 allowed Administration alone to bypass it; upgrading tightens the check without granting another role. User lookup and 1854's one-person diagnostics/refresh also require both roles.

Normal sign-in asks only for `openid email profile`. Optional Teams connection asks for delegated Graph permissions; billing separately requests configured delegated Power Platform permissions and uses `/signin-agent-costs`. Neither optional consent is required simply to sign in.

Operational administration records can identify the account that connected, changed settings or started a job. That is not a grant to see named individuals' activity: per-person analytics/exports still require See PII. Leadership and prompt-category aggregate suppression is not relaxed by See PII.

## Secrets & Key Vault

- The runtime account's **client secret** is stored in **Key Vault** and read by the importer at run time; it is also present as the `ClientSecret` app setting created by the installer.
- Certificate authentication protects the stored credential in Key Vault, but the runtime **downloads the private key** for use in its process. It is not non-exportable remote signing. Check each Azure adapter's credential requirements before removing `ClientSecret`; the optional prompt backend's RBAC path uses a client-secret credential. See [Certificate authentication](Certificate%20Authentication).
- The installer grants vault access to three identities. How depends on the vault's permission model: a vault **access policy**, or, on a vault that uses the **Azure RBAC** permission model (which some Azure Policy baselines require), the equivalent built-in roles at vault scope:

  | Identity | Access policy | Azure RBAC permission model |
  |---|---|---|
  | Runtime app | Secrets Get/List; certificates Get | **Key Vault Secrets User** and **Key Vault Certificate User** |
  | App Service managed identity | Secrets Get; certificates Get | **Key Vault Secrets User** and **Key Vault Certificate User** |
  | Installer app (writes the runtime secret) | Secrets Get/List/Set/Delete/Recover/Backup/Restore; certificates Get | **Key Vault Secrets Officer** and **Key Vault Certificate User** |
- **The Teams calls webhook no longer carries the client secret** (since Stable 1856, [PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)). The webhook is anonymous, so Graph authenticates each call notification with the subscription's `clientState`. Builds before 1856 used the client secret itself, so it was sent with every notification and stored in every message on the calls Service Bus queue and its dead-letter queue, and message tracing could capture it from Graph's subscription responses. From 1856 the solution derives a one-way value from the secret instead and removes it before queuing. **Rotate the client secret after upgrading**, and delete dead-lettered messages and message-tracing captures from before the upgrade. See [Teams and calls troubleshooting → After upgrading from a build before 1856](Teams%20and%20Calls%20Troubleshooting#after-upgrading-from-a-build-before-1856).
- **The installer's saved configuration file** holds the SQL administrator password and both app registrations' client secrets, encrypted with the file's password; its other settings are plain JSON. **Since Stable 1859** ([PR #825](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/825), [PR #835](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/835)) those secrets are encrypted with a key derived by PBKDF2-SHA256 at 600,000 iterations, with an HMAC integrity check (schema 3.6.0). Earlier installers used PBKDF2-SHA1 at 1,000 iterations, with no integrity check, which makes guessing the password offline cheap. The first 1859 save over an older file keeps a byte-for-byte `<name>.v1-backup.json` copy beside it for older installers. That copy holds the secrets under the old encryption, with the folder's default permissions rather than any you tightened on the original, so delete it once you no longer need to go back. See [Saved secrets and older installers](Installer%20Configuration%20Workspace#saved-secrets-and-older-installers-schema-360).
- **The installer keeps its secrets out of the database and its command lines, since Stable 1859** ([PR #814](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/814)). The configuration snapshot it records in `sys_configs` with each install, which **Administration → Install log** shows, no longer carries the encrypted secrets, and it passes the database credentials to its downloaded copy in a temporary file that only your Windows account can open, not on the command line, which process auditing records. Installs before 1859 could expose those secrets in both places, so consider rotating them: see [After upgrading from a build before 1859](#after-upgrading-from-a-build-before-1859) and [Web portal → Install log](Web%20Portal#install-log).

### After upgrading from a build before 1859

Before Stable 1859, every installation stored a snapshot of its configuration in the database table `sys_configs`, in the configuration file's own format. The snapshot included the SQL administrator password and both app registrations' client secrets, encrypted, and **Administration → Install log** showed it to everyone who held the **Administration** permission (`Portal.Administration`). Only your configuration-file password and the older, weaker encryption described above protected those values, so anyone who could see them could attack that password offline. The schema upgrade also passed the database connection string to the downloaded control-panel app on its command line, with the SQL administrator password or the installer's client secret in it, and Microsoft Defender for Endpoint, Sysmon and Security event 4688 all record command lines.

Stable 1859 ([PR #814](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/814)) stops this:

- The snapshot leaves out every secret.
- The Install log removes the secrets from older rows before it shows them.
- **Older rows are scrubbed.** When an installation registers its configuration with the control-panel app from 1859 or later, it removes the secrets from the earlier rows of `sys_configs`. This isn't a migration: it happens only when you run the installer.
- The database credentials reach the control-panel app in a temporary file that only the current user can read, and the file is deleted after use.

**1859 stops the exposure, but it can't undo it.** So:

1. Run one upgrade with the installer, so that the older rows are scrubbed.
2. Consider rotating the SQL administrator password and both app registrations' client secrets if any of these could have reached them:
   - people you don't trust with them who held **Administration**, which is every signed-in user while `EnforcePortalRoles` is `false`;
   - anyone who could read `sys_configs`, including in a copy or backup of the database;
   - anyone who can read the process-auditing logs of the machines you ran the installer on.

**If you rotate them, put the new values in the installer's configuration file too, and save it.** On every run the installer writes the runtime app's client secret into Key Vault and the web app's `ClientSecret` setting. On a deployment that signs in to SQL with the administrator login, it also writes the SQL administrator password into the web app's `SPOInsightsEntities` connection string and the Automation account's `SQLCredential`. A configuration file that still holds an old value puts it back on the next run.

- **The runtime app's client secret:** follow [Teams and calls troubleshooting → Rotating the client secret](Teams%20and%20Calls%20Troubleshooting#rotating-the-client-secret), even if you don't import Teams calls. Afterwards [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection#connection-and-probe-operations) needs reconnecting, if you use it, and so can the [Copilot Studio consumption connection](Agent%20Costs%20Power%20Platform%20Access#consumption-connect-the-billing-administrator).
- **The SQL administrator password:** reset it on the SQL server, then enter it in the installer and run it. Until the installer has run, a deployment that signs in to SQL with that login can't connect to the database.
- **The installer app's client secret:** create a new one on the installer app registration, enter it in the installer and save, then delete the old one.

## Where delegated Teams tokens are stored

Teams deep analytics stores one delegated refresh token per authorised Team in the solution storage account, in the `AnalyticsState` table under `PartitionKey = TeamsAuth` with the Team id as the row key. These are secrets: anyone who can read that table through storage account keys or Storage Table Data Reader/Contributor can read the stored tokens. Restrict storage account key access and RBAC accordingly.

The signed-in administrator's own portal token is not stored in `AnalyticsState`; it only lives in the encrypted authentication cookie for the web app session.

The [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection) connection keeps its delegated reader's token cache in its own `CopilotCostConnections` table in the same storage account. **Since Stable 1859** ([PR #825](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/825)) that cache is encrypted at rest, with keys derived from the runtime app's client secret or Key Vault certificate; a cache that an earlier build stored unencrypted is encrypted the first time it's used. **After you rotate that secret or certificate, reconnect the credit history**: see [Connection and probe operations](Experimental%20Copilot%20Credit%20Connection#connection-and-probe-operations).

## Authenticating to Azure services (RBAC-first)

The solution prefers **Entra ID (RBAC) authentication over keys** wherever the service supports it:

| Service | How the runtime authenticates |
|---|---|
| Service Bus | Entra ID RBAC: *Azure Service Bus Data Owner* on the Teams calls queue, `graphcalls`, only: not on the namespace or the resource group (since Stable 1859; earlier installers assigned it on the resource group). **No SAS keys** — works with namespaces that have local/SAS auth disabled. It's Data Owner rather than Data Sender and Data Receiver because the portal's Health page reads the queue's message counts, which needs the [Manage right](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-sas#rights-required-for-service-bus-operations). |
| Storage | Connection-string account key when available and shared-key access is allowed; otherwise Entra ID RBAC. The runtime state table (`AnalyticsState`) and the audit-import checkpoint table need *Storage Table Data Contributor*; blob containers (logs, PowerShell SQL extensions and, when it's on, [message tracing](Message%20Tracing#message-tracing)) need *Storage Blob Data Contributor*. Both are assigned on the solution's storage account. |
| Cognitive Services | Key, with automatic fallback to Entra ID RBAC (*Cognitive Services User*, on the Azure AI Language account) when key auth is disabled. |
| Prompt-categorisation backend | Optional resource key, with 401/403 fallback to runtime client-secret Entra authentication (*Cognitive Services OpenAI User*, on the Azure OpenAI account). Redirects are refused; provisioning does not authorise processing. |
| Key Vault | Entra ID token, authorised by a vault access policy (Get/List secrets) or, on an RBAC-model vault, *Key Vault Secrets User* and *Key Vault Certificate User*. See [Secrets & Key Vault](#secrets--key-vault). |
| <a id="microsoft-entra-id-for-azure-sql"></a>SQL Database | **Microsoft Entra ID token auth** when the connection string carries no SQL login — works with servers that have SQL authentication disabled. Falls back to SQL authentication via the `SPOInsightsEntities` connection string. See [SQL Entra Access](SQL%20Entra%20Access#microsoft-entra-id-for-azure-sql). |

## Network security

- **Private endpoints** connect the solution's PaaS resources to a VNet. Public access is disabled only if you also clear **Allow public network access on Azure PaaS resources** in the installer's **Networking** section. The installer re-applies that saved setting on every run, so while it is ticked, the next upgrade tries to re-open public access on resources you locked down by hand (storage accounts excepted). Application Insights and Log Analytics stay public either way, unless you configure an Azure Monitor Private Link Scope yourself. See [Private endpoints](Private%20Endpoints).
- The installer can enable the **Key Vault firewall** and the **SQL Server firewall**, allow-listing the installer's IP and the App Service outbound IPs.
- See the [Network & firewall rules](Prerequisites#network--firewall-rules) the installer machine needs.

## Data privacy

- Reporting facts are stored in **your SQL database**; configuration/checkpoints/credentials are also kept in your Storage account. Optional AI enrichments send content to the configured Azure service for processing, and optional anonymous telemetry sends aggregate metadata to its receiver. Review each flow separately; storage location alone does not prove a processing boundary.
- **De-identified (anonymised) usage reports must be turned _off_** in the Microsoft 365 admin center, otherwise activity can't be matched to real users. See [Prerequisites → Tenant & subscription configuration](Prerequisites#tenant--subscription-configuration).
- **Whose data is collected:** `UserGroupsFilter` limits every import to the direct members of named Entra groups; people outside them are left out, or stored as the anonymous Unknown User on calls they share with a member. It is not retroactive, but the web portal's **Administration → User scope** page can purge what was imported earlier about people outside the groups - see [Purging people outside the scope](User%20Scope%20and%20Purge#purging-people-outside-the-scope). **If the groups can't be read** (for example, `Group.Read.All` isn't granted), the imports keep using the membership they last resolved or, if none has been resolved since the WebJob started, import **everyone** until the groups can be read again, logging an error every cycle. The Copilot AI interaction history import fails closed instead and imports nobody. See [Importer tuning → Restricting imports to Entra groups](Importer%20Tuning%20Reference#restricting-imports-to-entra-groups-usergroupsfilter).
- **Content & sentiment:** when Azure AI Language (Cognitive Services) is enabled, Teams chat, page comments, (optional) sent-email bodies **and (optional) Copilot prompts** are scored for sentiment/keywords. This is optional and off unless configured.
- **Anonymous usage telemetry is on by default (opt-out).** It never sends tenant, user or content identifiers. It does send, at most once a day, the build, which imports are switched on, per-table row counts and sizes, the number of records enriched by Azure AI Language and, where reported, privacy-protected adoption aggregates. It is not “only the version.” **To opt out,** untick **Allow anonymous usage reporting to help improve the product** in the installer's **Review & deploy** section, then deploy. The importer follows the configuration recorded by the last deployment, so unticking the box without deploying changes nothing. See [Telemetry Service](Telemetry%20Service) for the full payload.
- **Message tracing**, an optional diagnostic that is off by default, saves verbatim API responses, which can contain personal data, to a blob container in the solution's storage account for as long as it's switched on. See [Troubleshooting → Message tracing and privacy](Message%20Tracing#message-tracing-and-privacy).
- What is (and isn't) collected per workload: [What data is collected](Data%20Collection).

### Copilot prompt content

*Applies to the `CopilotInteractionHistory` import, added in Stable build 1807. Off by default.*

Azure AI Language and Foundry categorisation are separate prompt-enrichment decisions. Neither is implied by ordinary audit collection or a model resource's existence.

**Retention is a separate decision.** Since Stable 1867, full capture can store prompt and response text in SQL, and response summaries can send responses to a model and store its summaries. Both are off by default. Review [who can read Copilot conversations](Portal%20Permissions#copilot-conversations) before opting in. Granting a role does not turn either option on.

**With history on, Azure AI Language absent and Foundry categorisation disabled:** default analytics persistence keeps only derived statistics, not prompt/response text. The history endpoint itself returns that text in importer memory; leaving Language unconfigured alone is not sufficient if Foundry is independently opted in.

**With `CopilotInteractionHistory` on and Cognitive Services _also_ configured:**
prompt text is **sent to Azure AI Language** so that a language, a sentiment score and keywords can be extracted. Even with full capture off, the **extracted keywords are stored**, and a keyword can amount to a whole short prompt. So:

- Prompt content leaves the tenant boundary for analysis.
- A recognisable fragment of it is persisted in `copilot_interaction_keywords` → `keywords`.
- **Since Stable 1875** ([PR #1076](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1076)), the resulting keyword word cloud is shown only to readers with [See PII](Portal%20Permissions). In earlier builds, anyone with access to the Reports page can see it; from Stable 1860, readers without See PII see only phrases used by 5 or more people.

**Since Stable 1875: near-verbatim phrase filtering.** The importer discards an extracted phrase if it
matches at least 80% of the submitted prompt as one contiguous span, ignoring differences in case
and whitespace. This happens after Azure AI Language returns its results, so it does not change
what is sent to the service. Previously stored phrases are not rewritten. Shorter phrases can
still contain sensitive information and are not governed by the conversation-content role.
Set `CopilotInteractionKeyPhrasesEnabled=false` to stop extracting new key phrases without
turning off sentiment or language detection.

Three controls are worth knowing about:

| Control | Effect |
|---|---|
| Leave Azure AI Language unconfigured **and** Foundry categorisation disabled | No prompt-analysis call to either enrichment service. History statistics remain; Language-only charts are hidden. |
| `UserGroupsFilter` | Scopes the import to named groups. **Without it the import is tenant-wide**, so set it if you intend a pilot. |
| `Clean Data By User StoredProc.sql` | Per-user erasure: creates `dbo.CleanDataByUser`, which deletes what the database stores about one person, including their interactions, sessions, watermarks, extracted keywords and usage-report rows. The installer doesn't deploy it. **Since Stable 1859** ([PR #815](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/815)) it matches the portal's [User scope purge](User%20Scope%20and%20Purge#purging-people-outside-the-scope): it runs in one transaction, and it anonymises rather than deletes shared Teams calls and other people's replies. The copy in earlier builds fails part-way for a person with data in several areas, and leaves them half-erased. **Re-run the `CREATE OR ALTER` after upgrading**, from [`Clean.Data.By.User.StoredProc.sql`](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/download/1859/Clean.Data.By.User.StoredProc.sql), attached to [Stable 1859](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1859): an older deployed copy leaves data behind. Stop the Office 365 importer WebJob while the procedure runs. For what it and the portal's purge each keep, see [User scope and purge → What each erasure path keeps](User%20Scope%20and%20Purge#what-each-erasure-path-keeps). |

<a id="upcoming-foundry-categorisation"></a>
### Foundry categorisation

Read [Prompt categories](Prompt%20Categories) before enabling it. The model receives **user prompts only**, not responses, tools or a separate user identity. Prompts may themselves contain PII; this is **not a redaction service**. A configured/provisioned deployment alone is not permission to send them: a valid **durable administrator opt-in** is required, and unreadable/invalid/memory-only config fails closed.

The pipeline stores category/version facts and optional **administrator-authored** Directing/Supervising annotations—no prompt text, model rationale or free-form output. Those annotations are not model-inferred human modes or a Work Trend Index score. The product does not implement O*NET mapping or establish accuracy from a mocked test.

The default cap is 1,000 prompts/cycle (1–10,000 configurable), batches are at most ten with two concurrent requests, and inputs are bounded/truncated. Sampling, refusals, suppression and failed/capped coverage mean this is not a tenant census. Assess model-service processing region/deployment type, abuse-monitoring/retention terms, token costs and your own approved accuracy evaluation separately.

Taxonomy versions are immutable. Failed or capped prompts are **not automatically retried or recategorised**, even if conversation content is retained. Saving disable applies to the next cycle's captured configuration; **pause the Office365ActivityImporter immediately** to halt a current cycle. Submitted requests can still finish at the service.
