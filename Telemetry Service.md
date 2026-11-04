> **Status:** the API endpoint, Cosmos DB persistence and the maintainers' dashboard, behind Microsoft Entra sign-in, are in place. Setup and deployment steps are in the service's [README](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/dev/src/TelemetryService/README.md).

The Telemetry Service is a small companion web app, shipped alongside the analytics engine in this repository, that **receives anonymous usage telemetry** from running Microsoft365-Analytics-Insights deployments and **visualises it** for the project maintainers.

It is **not** a tenant-facing analytics report. It is the back-office dashboard the project team uses to understand how the engine is deployed in the wild (versions in use, which workloads are enabled, rough dataset sizes), so that compatibility, performance and upgrade work can be prioritised against real usage.

## What it is, and what it is not

| | |
|-|-|
| **Audience** | Project maintainers only. |
| **Hosted instance** | Private. Sign-in is MSAL-protected; the URL is not for public consumption. |
| **Source code** | Public — lives in this repo under [`src/TelemetryService/`](https://github.com/pnp/Microsoft365-Analytics-Insights/tree/dev/src/TelemetryService). Anyone can read, fork, or self-host it. |
| **Tenant data** | None. The service never sees customer content, user identities, mailboxes, audit events, files, or anything imported by the analytics engine. |
| **What it stores** | Only the anonymous usage stats described below, keyed by a random per-install client GUID. |

## What gets sent to the service

Unless an administrator has switched usage reporting off (see [Privacy](#privacy)), each deployed analytics engine posts an [`AnonUsageStatsModel`](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/dev/src/AnalyticsEngine/Common/UsageReporting/AnonUsageStatsModel.cs) payload (defined in the existing `UsageReporting` library and shared with the Telemetry Service via a project reference). The payload contains:

| Field | Description |
|-|-|
| `AnonClientId` | Random GUID generated once per install. Not linked to any tenant, user, domain or subscription. |
| `BuildVersionLabel` | Build version of the engine sending the report (e.g. release tag). |
| `ConfiguredSolutionsEnabledDescription` | Which solutions (Analytics, SharePoint Insights, Copilot, …) are switched on. |
| `ConfiguredImportsEnabledDescription` | Which importers are switched on (SharePoint, Teams, Outlook, Sent Email, Power Platform, …). |
| `TableStats[]` | Per-SQL-table row count and size in MB. No row content, only table-level totals. |
| `DataPointsFromAITotal` | Total records enriched by Azure AI Language calls (sentiment / language / keyphrase). |
| `Generated` | UTC timestamp the snapshot was produced. |
| `Adoption` (when reported) | Bounded privacy-protected adoption/licence-activity aggregates; counts/bands/coverage, not identities or prompt content |

Current reporters create a **random opaque ID**, carry it forward from `sys_telemetry_reports`, and retire the old unsalted tenant-derived ID once. That can split the receiver's history; clearing stored reports rotates the ID again. Older telemetry should not be assumed anonymous merely because its ID looked hashed.

This flow still sends **aggregate operational metadata** (including table sizes/counts), not “only a version.” Review the setting and retention accordingly. It is separate from Azure AI prompt processing.

Payloads are signed with a shared `TelemetrySecret` (verified server-side via `AnonUsageStatsModel.IsValidSecretForThisObject`), so payloads that aren't signed with it are rejected. Official release builds all carry the same secret, so it filters out casual or malformed traffic; it doesn't prove which deployment sent a report. **Wire format compatibility with already-deployed importers must be preserved** when the model evolves.

## Architecture

```
[ Deployed engine ]  --HTTPS POST /api/telemetry-->  [ Telemetry Service ]  -->  [ Cosmos DB ]
   (anon stats)                                       ASP.NET Core API +          - current container
                                                       React / Vite SPA            - history container
                                                       MSAL sign-in (UI)
```

Components under `src/TelemetryService/`:

| Folder | Description |
|-|-|
| `Web.Server/` | ASP.NET Core (`net10.0`) host. Exposes `POST /api/telemetry`, validates the shared-secret hash, and persists via `StatsSaveService` + `CosmosTelemetrySaveAdaptor` from the shared `UsageReporting` project. |
| `web.client/` | React 19 + Vite SPA with the maintainers' dashboard: **Overview**, **Clients**, **Tables**, **Copilot** and **Adoption** tabs. |
| `TelemetryService.slnx` | Slim solution wiring the SPA, the server, and the shared `UsageReporting` project. |

Cosmos DB stores two containers:

* **Current** — one document per `AnonClientId`, overwritten on each update. Used by the dashboard for "what is deployed right now".
* **History** — append-only `HistoricalUpdate` documents, used for trend lines over time.

## Authentication

* **Inbound telemetry (engine → service)** is checked against the shared secret signed into each payload: one secret, carried by every official release build.
* **Cosmos DB access (service → data)** uses Microsoft Entra ID (`DefaultAzureCredential`) — the Cosmos account has local key authorisation disabled, and the service signs in with the developer's Visual Studio / Azure CLI credentials locally and with a managed identity when running in Azure. Set `AZURE_TENANT_ID` if the Cosmos account is in a different tenant than your default sign-in.
* **Dashboard sign-in (user → UI)** uses Microsoft Entra ID (MSAL). The dashboard's read APIs need both the `Telemetry.Read` delegated scope and the `Telemetry.Dashboard.Read` app role, so only people assigned that role can query them.

## Configuration

`appsettings.json` ships with logging defaults only. The runtime settings below come from user-secrets, environment variables, or App Service configuration — **never** committed:

| Setting | Required | Description |
|-|-|-|
| `TelemetrySecret` | yes | Shared secret used to verify inbound payload hashes. Must match the secret configured in the importers that send to this instance. |
| `CosmosDb:AccountEndpoint` | yes | Cosmos account URL, e.g. `https://<account>.documents.azure.com:443/`. |
| `CosmosDb:DatabaseName` | yes | Database name. |
| `CosmosDb:ContainerNameCurrent` | yes | Container for the latest snapshot per client. |
| `CosmosDb:ContainerNameHistory` | yes | Container for historical snapshots. |
| `CosmosDb:ContainerNameAnnotations` | optional | Container for maintainers' notes on which organisation a client ID belongs to (see [Privacy](#privacy)). Defaults to `annotations`. |
| `AzureAd:Instance` | yes | Microsoft Entra sign-in authority, e.g. `https://login.microsoftonline.com/`. |
| `AzureAd:TenantId` | yes | Tenant that holds the dashboard's app registration. |
| `AzureAd:ClientId` | yes | Client ID of the dashboard's single-tenant SPA/API app registration. |
| `AzureAd:Scopes` | yes | The delegated scope the dashboard requests: `Telemetry.Read`. |
| `MaxDashboardItems` | optional | The most client records one dashboard request reads from Cosmos DB. Defaults to 5000. |
| `DashboardCacheSeconds` | optional | How long the dashboard caches its Cosmos DB reads. Defaults to 60; `0` turns caching off. |
| `AZURE_TENANT_ID` | optional | Override when the Cosmos account is in a different Entra tenant than the developer's default sign-in. |

## Privacy

* Current builds send no tenant identifiers, user identifiers, domains, email addresses, file/site URLs, or audit event content. Earlier builds identified each deployment by an unsalted ID derived from the tenant ID; current builds replace it with a random one (see [What gets sent to the service](#what-gets-sent-to-the-service)).
* The `AnonClientId` is generated locally by the engine, so the project maintainers can't tell from the telemetry which organisation a client is. A maintainer records that only when a customer asks for their reports to be recognised and gives the client ID from their own importer logs.
* Reporting is **on by default, and can be switched off**. Official release builds include the service's address, and the installer's **Allow anonymous usage reporting to help improve the product** option, under **Review & deploy**, starts ticked. Untick it and deploy again, and the importer stops sending reports: it checks the most recently applied configuration before each upload.
