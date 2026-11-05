> Installing the solution **by hand** — the fallback when the installer application cannot be used. Prefer the [installer-driven install](Deployment%20Guidance) where possible.
>
> **Before you start:** complete the [Prerequisites](Prerequisites) and create the two [app registrations](App%20Registrations%20Setup). See the [Configuration reference](Configuration%20Reference) for each setting's purpose and authentication requirements.
>
> **"Manual" means no automated Azure provisioning, not no installer at all.** Stage 2 still creates the database schema with the release's `ControlPanelApp.zip`: run its `AnalyticsInstaller.exe` and use **File → Upgrade Database Schema**, which only touches the database ([how](SQL%20Upgrade%20Troubleshooting#forcing-schema-updates)), or run `deploy/Deploy-AppServiceContent.ps1` with `-RunDbUpgrade`. Neither creates any Azure resources.

Follow these stages in order:

1. **[Azure resources](Manual%20Install%20Azure%20Resources)** — create the core resources; add Service Bus and Azure AI Language only for the features you enable. Runtime state uses the existing Storage account, **not Redis**. See [Architecture & costs](Architecture%20and%20Costs#minimum-small-poc) for a small proof of concept.
2. **[Deploy the binaries](Manual%20Install%20Deploy%20Binaries)** — initialise or upgrade the database, publish a matching set of website and WebJob packages through Kudu over HTTPS, then configure the App Service.
3. **[Web tracking & final config](Manual%20Install%20Web%20Tracking%20and%20Config)** — if required, deploy AITracker and the SPFx extension; configure portal sign-in, app roles and SharePoint URL scope.

When all three stages are complete, [verify the deployment](Verify). Do not start new binaries against an older database schema.

## Configuration Inventory

**Every value below is synthetic.** Replace placeholders privately in your deployment; never put configuration secrets or tenant-specific examples in public issues, screenshots or source control.

### Application settings

| Name | Synthetic example | Required? |
|---|---|---|
| `ClientID` | `00000000-0000-0000-0000-000000000000` | Runtime app's client ID |
| `TenantGUID` | `00000000-0000-0000-0000-000000000000` | Runtime tenant ID |
| `ClientSecret` | `<runtime-client-secret>` | Secret-authentication path; see [certificate authentication](Certificate%20Authentication) for the alternative |
| `KeyVaultUrl` | `https://contosoanalytics.vault.azure.net/` | Runtime credential store; grant the documented vault access |
| `WebAppURL` | `https://contosoanalytics.azurewebsites.net/` | Exact HTTPS portal root, including its trailing slash |
| `ImportJobSettings` | `GraphUsersMetadata=True;Copilot=True;WebTraffic=False;Calls=False` | Explicitly list the imports you want; every omitted flag defaults off |
| `AppInsightsConnectionString` | `InstrumentationKey=00000000-0000-0000-0000-000000000000;IngestionEndpoint=https://<regional-ingestion-host>/;ApplicationId=00000000-0000-0000-0000-000000000000` | Solution diagnostics, and the web-traffic import's query access: the importer reads the `ApplicationId` from this string and signs in with the runtime app |
| `CognitiveEndpoint` | `https://contosolanguage.cognitiveservices.azure.com/` | Optional Azure AI Language enrichment |
| `CognitiveKey` | `<language-service-key>` | Optional; [RBAC fallback](Configuration%20Reference#cognitive-services-optional) is supported |

`AppInsightsAppId` and `AppInsightsApiKey` are no longer read: since build 1543 the importer queries Application Insights with the runtime app's Entra ID credentials instead of an API key, so you can delete them. The SharePoint tracker uses the same **connection string**, not the instrumentation key.

### Connection strings

| Name | Synthetic example | App Service type |
|---|---|---|
| `SPOInsightsEntities` | `data source=contosoanalytics.database.windows.net,1433;initial catalog=ContosoAnalytics;persist security info=True;user id=<sql-login>;password=<sql-password>;MultipleActiveResultSets=True;Connection Timeout=120` | `SQLAzure` |
| `Storage` | `DefaultEndpointsProtocol=https;AccountName=contosoanalytics;AccountKey=<storage-account-key>;EndpointSuffix=core.windows.net` | `Custom` |
| `AzureWebJobsStorage` | Same storage account connection string | `Custom` |
| `AzureWebJobsDashboard` | Same storage account connection string | `Custom` |
| `ServiceBus` | `Endpoint=sb://contosoanalytics.servicebus.windows.net/;EntityPath=graphcalls` | `Custom`; only with `Calls=True` |

The SQL example uses SQL authentication. For Microsoft Entra authentication, use the [documented SQL connection and contained-user setup](SQL%20Entra%20Access#microsoft-entra-id-for-azure-sql), not a partially edited SQL-login example.

`Storage` supplies the **`AnalyticsState` Azure Table** and audit-import checkpoints. The WebJobs host settings alone do not configure the solution's runtime state. When Table access uses Entra authentication, grant the runtime identity **Storage Table Data Contributor**; Blob permissions do not include Table permissions. Private-only deployments need both **blob and table** private endpoints and working DNS.

Service Bus uses **Azure Service Bus Data Owner** RBAC; a SAS policy is not a substitute. No `Redis` connection string is used by current releases.

### Optional Copilot services

Enable these separately, only after their prerequisites are ready:

- [Copilot usage reports and prompt history](Copilot#required-permissions) have separate Graph permissions and opt-in flags.
- [Agent costs setup](Agent%20Costs%20Setup) covers billing access and Azure Cost Management scopes.
- The current **.NET Framework release** includes optional [Agent 365 catalog](Agent%20365%20Package%20Catalog) and [prompt categories](Prompt%20Categories), introduced in 1852, and the [Copilot credit history preview](Experimental%20Copilot%20Credit%20Connection), introduced in 1856. All three default off; model provisioning is not prompt-processing permission. Stable 1856 introduced saved schema 3.5.0 and four EF migrations ([details](Upgrade%20to%20Build%201856)); Stable 1857 added no migrations; Stable 1859 added none either, and moved the saved schema to 3.6.0, which older installers can't read ([details](Installer%20Configuration%20Workspace#saved-secrets-and-older-installers-schema-360)).

Use [Updating the solution](Updating%20the%20solution) for the exact migration chain and saved-configuration changes. This manual inventory is not an instruction to enable every import.
