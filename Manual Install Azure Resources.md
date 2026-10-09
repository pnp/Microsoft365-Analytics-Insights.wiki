> **Manual installation - stage 1 of 3.** [Overview](Installation-%E2%80%93-Manual-Setup) | Next: [2. Deploy the binaries](Manual%20Install%20Deploy%20Binaries)

## Create Azure PaaS Resources

The engine stores reporting data in SQL and runtime state in Azure Table storage. Application Insights supplies diagnostics and, when web tracking is enabled, the client telemetry the importer reads. Its retention is configured separately from SQL retention; do not assume a fixed three-month limit.

### Create Storage Account

Create a storage account for the WebJobs host, blobs and the **`AnalyticsState`** runtime-state table. Configure **`Storage`**, **`AzureWebJobsStorage`** and **`AzureWebJobsDashboard`** later; the host settings do not replace the solution's `Storage` setting.

For Entra-authenticated Table access, grant the runtime service principal **Storage Table Data Contributor**. Grant **Storage Blob Data Contributor** for blobs. Neither role substitutes for the other. In a private-only deployment create and test both **blob and table** private endpoints; see [Private endpoints](Private%20Endpoints#storage-account).

>Locally Redundant Storage (LRS) is fine for this scenario, and the most economical.

![A screenshot of a computer Description automatically generated](media/manual-setup-create-storage-account.png)

Copy the connection string for this storage account; they will be needed to configure the web-jobs later.

![A screenshot of a computer Description automatically generated](media/manual-setup-create-storage-account-2.png)

>**Keep a copy of this key.** We’ll need it for later.

### Create & Configure Application Insights

Application Insights is what Microsoft 365 Advanced Analytics Engine uses to build user session data.

Create Application Insights app to receive telemetry data from SharePoint. Use the same region as your storage account to avoid unnecessary data transfer fees.

![A screenshot of a computer Description automatically generated](media/manual-setup-create-configure-application-insights.png)

Create a **workspace-based** Application Insights resource and select its Log Analytics workspace. See [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview).

1. Take note of the Application Insights **instrumentation key**, from properties blade.

    ![A screenshot of a computer Description automatically generated](media/manual-setup-create-configure-application-insights-2.png)

    You also will need this instrumentation key later to configure the client-side code (AITracker.js) for Microsoft 365 Advanced Analytics Engine.

    The instrumentation key is also the "**AppInsightsInstrumentationKey**" value used for web-job trace logging, and optionally "**APPINSIGHTS_INSTRUMENTATIONKEY**" configuration value used for Azure app-service general runtime logging.

2. Configure API access to Application Insights. Create a new API called "O365 Adv Analytics" and add permissions "Read telemetry" only. Click "generate key"
3. Copy the key value of the new permission:

    ![Graphical user interface, application Description automatically generated](media/manual-setup-create-configure-application-insights-3.png)

    The key value is the "**AppInsightsApiKey**" configuration value for the app-service.

4. Back in the previous screen, copy the "Application ID" value. This is the "AppInsightsAppId" configuration value.

    Application Insights is now fully configured.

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

![A screenshot of a computer Description automatically generated](media/manual-setup-create-configure-app-service-deployment-credentials.png)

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

        ![A screenshot of a computer Description automatically generated](media/manual-setup-create-sql-database-for-office-365-advanced-analytics-engine.png)

        **Note**: a "SQL server" is not actually a server, just a virtual endpoint which will host databases later.

        New server details:

    2. Same location as app-service.
    3. Server name as you wish.
    4. Create admin logon + password. **Save these details for later.** We need them to build a database connection-string.

        ![A screenshot of a computer Description automatically generated](media/manual-setup-create-sql-database-for-office-365-advanced-analytics-engine-2.png)

    5. In networking, make sure you enable

        ![A screenshot of a computer error Description automatically generated](media/manual-setup-create-sql-database-for-office-365-advanced-analytics-engine-3.png)

2. ..or select existing server in same region as App Service + storage account.
3. Create new database on the SQL server you created/selected:
    1. Basic is suitable only for a tiny, short-lived test (2 GB limit). The installer's production starting point is S2, not a capacity guarantee; see [Architecture & costs](Architecture%20and%20Costs#production-sizing-example).
    2. No elastic pool.
    3. Default collation for the database (SQL_Latin1_General_CP1_CI_AS).

Your database should now be ready!

The full connection string is configured when you [deploy the binaries](Manual%20Install%20Deploy%20Binaries). For Entra-only SQL, follow [Microsoft Entra ID for Azure SQL](Security%20Model#microsoft-entra-id-for-azure-sql), including contained database users for the runtime identities.

### Create Key Vault and configure credential access

Create a Standard Key Vault and configure the documented access policy for the runtime service principal and App Service identity. The standard installer stores the runtime client secret as **`appsecret`**; a manual deployment must also supply the effective **`ClientSecret`** App Service setting for secret authentication and **`KeyVaultUrl`**.

Grant the required **Get/List secrets** access. If using a certificate, follow [Certificate authentication](Certificate%20Authentication): the named certificate and its managed secret must be readable, and the matching public key must be on the runtime app registration. Confirm private connectivity before disabling the vault's public access.

### Create Service Bus Namespace + Queue

**Optional; required only for Teams Calls imports.** Skip this section when `Calls=False`. When enabled, Service Bus queues incoming call notifications for background processing.

1. Create a namespace. Basic is sufficient for a public-endpoint PoC; **Premium** is required for a private endpoint.
2. Create a queue named **`graphcalls`**.
3. Under **Access control (IAM)**, assign the runtime service principal **Azure Service Bus Data Owner**. The importer and webhook use Entra RBAC; creating a Listen/Send SAS policy alone does not grant their required access.
4. Configure the named **`ServiceBus`** connection string:

   ```text
   Endpoint=sb://contosoanalytics.servicebus.windows.net/;EntityPath=graphcalls
   ```

5. Enable `Calls=True` only after the queue and the public Graph notification endpoint are reachable. A private Service Bus queue is supported, but Graph must still be able to reach the website's webhook. See [Private endpoints → Limitations](Private%20Endpoints#limitations).

Do not copy keys from screenshots or publish connection strings. A namespace that disables local authentication is supported with the documented RBAC grant.

### Optional: Cognitive Services

The solution can use cognitive services to extract sentiment analysis from Teams channel chat and other areas of Microsoft 365, if enabled. If this is wanted, we need to create a service for it.

Search for "cognitive services" in the marketplace.

![A screenshot of a computer Description automatically generated](media/manual-setup-optional-cognitive-services.png)

Create a new resource.

![A screenshot of a computer Description automatically generated](media/manual-setup-optional-cognitive-services-2.png)

Ensure the same location is used as the rest of the solution.

Once created, copy the endpoint & 1st key values & **store for later**.

![A screenshot of a computer Description automatically generated](media/manual-setup-optional-cognitive-services-3.png)

All Azure PaaS resources have now been created!

---

**Next:** [Stage 2 - Deploy the binaries](Manual%20Install%20Deploy%20Binaries) - publish the web-jobs and website, then set the connection strings and app settings.
