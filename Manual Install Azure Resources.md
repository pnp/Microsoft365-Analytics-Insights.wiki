> **Manual installation - stage 1 of 3.** [Overview](Installation-%E2%80%93-Manual-Setup) | Next: [2. Deploy the binaries](Manual%20Install%20Deploy%20Binaries)

## Create Azure PaaS Resources

The engine stores reporting data in SQL and runtime state in Azure Table storage. Application Insights supplies diagnostics and, when web tracking is enabled, the client telemetry the importer reads. Its retention is configured separately from SQL retention; do not assume a fixed three-month limit.

### Create Storage Account

Create a storage account for the WebJobs host, blobs and the **`AnalyticsState`** runtime-state table. Configure **`Storage`**, **`AzureWebJobsStorage`** and **`AzureWebJobsDashboard`** later; the host settings do not replace the solution's `Storage` setting.

For Entra-authenticated Table access, grant the runtime service principal **Storage Table Data Contributor** on this storage account, and for blobs, **Storage Blob Data Contributor** on it. The installer assigns both there, not on the resource group. Neither role substitutes for the other. In a private-only deployment create and test both **blob and table** private endpoints; see [Private endpoints](Private%20Endpoint%20Manual%20Setup#storage-account).

>Locally Redundant Storage (LRS) is fine for this scenario, and the most economical.


Copy the connection string for this storage account; they will be needed to configure the web-jobs later.


>**Keep a copy of this key.** We’ll need it for later.

### Create & Configure Application Insights

Application Insights holds the solution's own logs and, if you track SharePoint pages, the page views that the tracker sends.

Create a **workspace-based** Application Insights resource and select its Log Analytics workspace. Use the same region as your storage account to avoid unnecessary data-transfer charges. See [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview).

Copy the resource's **connection string** from its **Overview** page. You need it in two places:

- the **`AppInsightsConnectionString`** app setting, which the WebJobs and the website use for their logs. The web-traffic import also reads the `ApplicationId` it queries from this string; and
- the tracker's configuration file, if you deploy the SharePoint tracker yourself (see [stage 3](Manual%20Install%20Web%20Tracking%20and%20Config)).

The web-traffic import queries Application Insights as the runtime app, with its Entra ID credentials; [Runtime permissions](Runtime%20Permissions) lists the access it needs. No API key is involved: builds since 1543 don't read the old `AppInsightsApiKey` and `AppInsightsAppId` settings.
### Create & Configure App Service Deployment Credentials

An Azure App Service is needed to host the web-jobs that perform the data processing in Microsoft 365 Advanced Analytics Engine: both to import the data from Application Insights, and to import activity data from Microsoft 365.

The same App Service hosts the **website and both continuous WebJobs**. Deploy `Website.zip` as well as the importer packages: the website supplies portal sign-in, administration and the Teams calls webhook.

>**Note**: It is also possible to just run these web-jobs as normal console applications on any Windows PC if App Services is not viable.

1. Create web-app (app service) to host the import web-jobs.
    1. Create service-plan if needed. Requirements.
        1. App-plan scale: **Basic (B1)** for a small PoC; use the [production starting point and sizing caveats](Architecture%20and%20Costs#azure-components) for production.
        2. Enable **Always On** so the continuous WebJobs do not stop when the website is idle.
        2. Location: **same location as storage account**.
        3. Operating system: **Windows**.
1. New App Service details:
    1. Operating system: **Windows**
        1. Runtime stack: **ASP.NET 4.8**
        2. Location: **same location as storage account**.
        3. Enabled Application Insights (monitoring tab): **no** – we don’t a separate instance from what we’ve already created.


1. Confirm the App Service SCM endpoint is reachable over HTTPS:
    1. The endpoint is `https://<app-name>.scm.azurewebsites.net`.
    2. If outbound traffic is restricted, allow TCP 443 to this hostname.
    3. If the App Service is private-only, run the deployment from a machine connected to the configured VNet with working private DNS.

Later, the website and WebJobs will be sent to this endpoint as one ZIP package – see [Deploy the binaries](Manual%20Install%20Deploy%20Binaries).

More information: <https://learn.microsoft.com/en-us/azure/app-service/deploy-zip>

### Create SQL Database for Microsoft 365 Advanced Analytics Engine

Microsoft 365 Advanced Analytics Engine data is held within a SQL Server database, either on-premises or preferably in Azure SQL Database. We recommend creating a database in Azure DB:

1. Create new SQL Database Server..
    1. Search at the top of Azure portal "SQL" and select "SQL servers".

        Choose **Create**, supply the approved resource group/region and a synthetic naming plan such as `contoso-analytics-sql`. See [create an Azure SQL database](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart).

        **Note**: a "SQL server" is not actually a server, just a virtual endpoint which will host databases later.

        New server details:

    2. Same location as app-service.
    3. Server name as you wish.
    4. Create admin logon + password. **Save these details for later.** We need them to build a database connection-string.


    5. Configure an approved network path for both installer and runtime: allow their required outbound addresses on a public server, or use private endpoints/routing/DNS. **Allow Azure services and resources** is a broad Azure-network exception, not a grant limited to this solution; it is not mandatory when an approved narrower path works.

        Check **Networking** on the logical SQL server, not just the database's IAM pane. A successful Entra sign-in does not establish network reachability; verify the installer and runtime paths separately.

2. ..or select existing server in same region as App Service + storage account.
3. Create new database on the SQL server you created/selected:
    1. Basic is suitable only for a tiny, short-lived test (2 GB limit). The installer's production starting point is S2, not a capacity guarantee; see [Architecture & costs](Architecture%20and%20Costs#production-sizing-example).
    2. No elastic pool.
    3. Default collation for the database (SQL_Latin1_General_CP1_CI_AS).

Your database should now be ready!

The full connection string is configured when you [deploy the binaries](Manual%20Install%20Deploy%20Binaries). For Entra-only SQL, follow [Microsoft Entra ID for Azure SQL](SQL%20Entra%20Access#microsoft-entra-id-for-azure-sql), including contained database users for the runtime identities.

### Create Key Vault and configure credential access

Create a Standard Key Vault and configure the documented access policy for the runtime service principal and App Service identity, or, on a vault that uses the Azure RBAC permission model, the equivalent roles (see [Security model → Secrets & Key Vault](Security%20Model#secrets--key-vault)). The standard installer stores the runtime client secret as **`appsecret`**; a manual deployment must also supply the effective **`ClientSecret`** App Service setting for secret authentication and **`KeyVaultUrl`**.

Grant the required **Get/List secrets** access. If using a certificate, follow [Certificate authentication](Certificate%20Authentication): the named certificate and its managed secret must be readable, and the matching public key must be on the runtime app registration. Confirm private connectivity before disabling the vault's public access.

### Create Service Bus Namespace + Queue

**Optional; required only for Teams Calls imports.** Skip this section when `Calls=False`. When enabled, Service Bus queues incoming call notifications for background processing.

1. Create a namespace. Basic is sufficient for a public-endpoint PoC; **Premium** is required for a private endpoint.
2. Create a queue named **`graphcalls`**.
3. Open the **`graphcalls`** queue and, under its **Access control (IAM)**, assign the runtime service principal **Azure Service Bus Data Owner**. That's where the installer assigns it: on the queue only, not on the namespace or the resource group. The importer and webhook use Entra RBAC; creating a Listen/Send SAS policy alone does not grant their required access. Data Sender and Data Receiver aren't enough either: the portal's Health page reads the queue's message counts, which needs Data Owner.
4. Configure the named **`ServiceBus`** connection string:

   ```text
   Endpoint=sb://contosoanalytics.servicebus.windows.net/;EntityPath=graphcalls
   ```

5. Enable `Calls=True` only after the queue and the public Graph notification endpoint are reachable. A private Service Bus queue is supported, but Graph must still be able to reach the website's webhook. See [Private endpoints → Limitations](Private%20Endpoints#limitations).

Do not copy keys from screenshots or publish connection strings. A namespace that disables local authentication is supported with the documented RBAC grant.

### Optional: Cognitive Services

The solution can use cognitive services to extract sentiment analysis from Teams channel chat and other areas of Microsoft 365, if enabled. If this is wanted, we need to create a service for it.

Search for "cognitive services" in the marketplace.

Use the Azure AI **Language** resource for the optional sentiment/key-phrase feature; this is not the separate prompt-category model. Review [Azure AI Language](https://learn.microsoft.com/en-us/azure/ai-services/language-service/overview), supported regions and your approved pricing tier.

Create a new resource.


Ensure the same location is used as the rest of the solution.

Once created, copy the endpoint & 1st key values & **store for later**.


All Azure PaaS resources have now been created!

---

**Next:** [Stage 2 - Deploy the binaries](Manual%20Install%20Deploy%20Binaries) - publish the web-jobs and website, then set the connection strings and app settings.
