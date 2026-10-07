Here are some common issues & resolutions for getting Microsoft 365 Advanced Analytics Engine setup.

Contents:

* [General Troubleshooting](#general-troubleshooting)
* [Getting Problem Logs](#getting-problem-logs)
* [Teams, Calls, Events Data Issues](#teams-calls-events-data-issues)
* [Network Restrictions for App Service HTTPS Deployment and SQL](#network-restrictions-for-app-service-https-deployment-and-sql)
* [Storage firewall blocks the importer (`403 AuthorizationFailure`)](#storage-firewall-blocks-the-importer-403-authorizationfailure)
* [Power BI Refresh Troubleshooting](#power-bi-refresh-troubleshooting)
* [Unexpected SharePoint Page Properties](#unexpected-sharepoint-page-properties)

## General Troubleshooting

Troubleshooting the system involves two steps:

1. Figure out which imports are working/not-working by detecting a "finished" event for each one.
2. For each import not finishing, what logs & errors are generated for it?

For step 2, the process is to disable everything except that failing import to get a clean set of traces and logs for when is fails.

There are several import flows in the system involved in any given import cycle:

* AppInsightsImporter import channels:
  * Web + events (from Application Insights).
* Office365ActivityImporter import channels:
  * Audit (from the Activity API).
  * Graph import:
    * User metadata
    * Usage reports (all)
    * Teams/channels

Each channel will report when it is successfully finished importing with a "FinishedSectionImport" custom event name in Application Insights, along with how long it took. When the importer has finished a whole cycle is a "FinishedImportCycle" event is logged; also with the total time taken.

![Graphical user interface, text, application Description automatically generated](media/troubleshooting-general-troubleshooting.png)

Here we can see import cycles per process, and in each cycle the sections being confirmed as completed.

On a healthy environment, with all imports enabled you will see (in no particular order):

* FinishedSectionImport - Hits import
  * FinishedImportCycle – **AppInsightsImporter**
* FinishedSectionImport - User Teams apps refresh
* FinishedSectionImport - Usage reports
* FinishedSectionImport - Teams import
* FinishedSectionImport - Audit events
* FinishedSectionImport - User metadata refresh
* FinishedSectionImport - User Teams apps refresh
  * FinishedImportCycle - **Office365ActivityImporter**

Check you can see these messages with this query in Application Insights:

```kql
customEvents | where name == "FinishedSectionImport" or name == "FinishedImportCycle"
```

This will give you all section finished events from both importer jobs. If you just want the activity imports, run this:

```kql
customEvents | where (name == "FinishedSectionImport" or name == "FinishedImportCycle") and operation_Name == "Office365ActivityImporter"
```

If you are missing any of those events within a 24-hour period and ImportJobSettings is set to import them, you should follow the below advice to start investigating why.

## Getting Problem Logs

If you suspect a problem with a particular flow the method to troubleshoot is the following:

1. Disable all other imports via the "ImportJobSettings" setting (see below).
2. Once configured, review exceptions logged for that single flow.
3. Confirm you can/cannot see the "FinishedSectionImport" event is seen for the flow.
4. Repeat the process with other import flows – verify each one can finish without fatal exceptions.
5. Check on the app-service-plan free memory especially. If there is a lot of data the import processes can crash from running out of memory. It can also be worth increasing the scale of the app-service-plan to a much higher SKU temporarily to verify the problem isn’t around performance.

If you find a fatal exception and it isn’t obvious what the cause is, please [open a GitHub issue](https://github.com/pnp/Microsoft365-Analytics-Insights/issues) with the details. We may need your configuration to reproduce the error with a debugger — **redact any secrets and real user data before sharing logs or configuration**.

## Teams, Calls, Events Data Issues

This data is all imported with the "Office365ActivityImporter" web-job. It imports data in the following order:

* Teams
  * User activity – usage & device reports
  * Teams, channels: apps installed, members, etc, per day
  * Deep analytics if enabled: channel chat metadata processing
    * Keywords
    * Sentiment score
    * Languages spoken
* Activity import
  * Audit-log import for SharePoint, and other enabled workloads.

### No Calls Data in Database

If you have no records in the "call_records" table, this could be for any number of reasons.

Call records are pushed from Graph into the solution via a webhook notification & a subscription, all of which should be created automatically. From the webhook, the call JSon is added to a service-bus queue & then picked-up by the importer web-job.

If call records aren’t being imported into SQL, you need to:

* Verify the Graph webhook is available.
  * Go-to the app-service webpage.
  * Click the "test webhook with validation POST" link to simulate a web-hook call.

![A screenshot of a computer Description automatically generated](media/troubleshooting-no-calls-data-in-database.png)

* Verify the subscription for Graph calls is created.
  * In Application Insights, log analytics: run this query:
    * To see if the webhook subscription was created ok from the importer web-job:

```kql
traces | where operation_Name == "Office365ActivityImporter" and (message contains "Verifying call webhook subscription" or message contains "Updated subscription" or message contains "Created subscription")
```

If you want to see webhook subscription failures:

```kql
traces
| where operation_Name == "Office365ActivityImporter" and message contains "Couldn't create webhook"
```

To see if the webhook has been called (which will add them to the service-bus queue for calls):

```kql
traces
| where operation_Name == "CallRecordWebhookController"
```

Check for service-bus processing messages.

```kql
traces
| where message contains "ServiceBus"
```

This data will tell you where in the chain the call records are failing.

**Note**: it can take 15-20 minutes for a call webhook to trigger, after a call.

#### No Events Data in Database

Check webjobs are running and any exceptions in Application Insights.

#### "Office365ActivityImporter" Web-Job Restarts

Also seen in logs: "FATAL ERROR: No org URLs found in database!".
Make sure there is at least one record in the "orgs_urls" table

![A computer screen shot of a computer screen Description automatically generated](media/troubleshooting-office365activityimporter-web-job-restarts.png)

Without anything here, all activity would be imported, so if the table is empty then the web-job aborts execution & hence this error.

### No Logging in Application Insights

If you see no data in Application Insights for any of the importer web-jobs like this:

![A screenshot of a computer Description automatically generated](media/troubleshooting-no-logging-in-application-insights.png)

You need to check the app-service logs to figure out why.

![A screenshot of a computer Description automatically generated](media/troubleshooting-no-logging-in-application-insights-2.png)

In this case, we’ve updated the system without migrating the database correctly to the new schema, so the data-layer (entity framework) can’t initialise the database correctly & crashes.

## Misc Errors

### "You don't have access to this database" when querying the SQL database yourself

You sign in to the Azure portal's **Query Editor** (or SSMS / Azure Data Studio) with Microsoft Entra ID, authentication succeeds, and then:

> **You don't have access to this database.** Your account (…) was authenticated successfully, but it doesn't have permission to access this database. Ask a database administrator to grant you access.

**This is expected on a new Entra-only install, and it is not a database-permissions problem.** The message is misleading: your sign-in really did succeed. The cause is that Azure allows exactly **one** Microsoft Entra administrator per SQL server, and the installer makes that administrator **its own service principal** — the identity that applies schema upgrades. Nobody can sign in interactively as a service principal, so no *person* has access until one is granted.

The solution itself keeps working: interactive administrator access is separate from the identities the solution uses, and the App Service and Automation account authenticate as themselves. (If importing is *also* failing, that is a different problem — check the installer log for contained-user grant errors.)

**Fix:** in the installer, open **Azure Config → SQL database users…**, add yourself (or a security group), and run the installer again. It signs in as the server's Entra administrator and creates a contained database user for you, granted `db_owner`. Step-by-step with screenshots: [Security Model → Give yourself access to query the database](Security%20Model#give-yourself-access-to-query-the-database).

> **Do not fix this with SQL server → Settings → Microsoft Entra ID → Set admin.** Azure permits only one Entra administrator per server, so assigning yourself *replaces* the installer's service principal, and your next upgrade fails with `Login failed for user '<token-identified principal>'`. See the next entry if you have already done it.

### Upgrade fails with "Login failed for user '\<token-identified principal\>'"

The install reaches the SQL connectivity test and stops:

```
Error testing SQL connection to 'contosoanalytics.database.windows.net':
'Login failed for user '<token-identified principal>'.'
```

**This is an authorisation failure, not a firewall or network problem**, and the error deliberately names no principal — SQL Server does not reveal which token identity it rejected.

The usual cause is that the SQL server's Microsoft Entra administrator was reassigned to a named person after the deployment was installed. Azure permits only one administrator per server, so that **replaced** the installer's service principal, and it can no longer sign in to apply schema upgrades. The install log line just above it tells you who the administrator is now:

```
SQL Server 'contosoanalytics' authentication: Microsoft Entra-only = True,
Microsoft Entra administrator = someone@contoso.com, SQL administrator login = present.
```

Note that **"SQL administrator login = present" does not help you here**: with Entra-only authentication enabled the server rejects SQL logins outright, so the administrator password in the installer is ignored. A SQL login probe against such a server returns `Login failed for user '…'. Reason: Azure Active Directory only authentication is enabled.`

**Fix, in order of preference:**

1. **Let the installer repair itself.** Running interactively, it offers to sign you in when SQL rejects it. Sign in with an account that *is* the server's current Entra administrator; it creates the contained database user it needs and the install continues. Your administrator assignment is left untouched, and later runs need no sign-in. A scripted/non-interactive run cannot do this and fails with the explanation instead.
2. **Put the installer's service principal back** as the server's Entra administrator (SQL server → Settings → Microsoft Entra ID), then grant people data access with **Azure Config → SQL database users** instead of by reassigning the administrator.
3. **Use a security group** as the administrator, containing both your administrators and the installer's service principal.

### Database Schema/Context Model Error

You may see this error:

*The model backing the 'SPOInsightsEntitiesContext' context has changed since the database was created.*

This is due to a mismatch between the solution binaries & the database; usually newer binaries running on an old schema.

The installer application can update the schema if needed & should be done when applying updates, with this option:

![A screenshot of a computer Description automatically generated](media/troubleshooting-database-schemacontext-model-error.png)

This option will use the installer in the software sources (not the installer running the install) to initialise & upgrade the database schema. The installer calls a copy of itself.

The reason we use the "downloaded" installer is so we can be reasonably sure the installer has the same context model version as the web-jobs being uploaded & installed, so there will not be any mismatches.

#### Forcing Schema Updates

If you want to forcibly update a database to the same data-model as the installer itself, you can do so via this menu option:

![A screenshot of a computer Description automatically generated](media/troubleshooting-forcing-schema-updates.png)

This window will perform the same operation as the proxy install, but in this installer instance.

![A screenshot of a computer Description automatically generated](media/troubleshooting-forcing-schema-updates-2.png)

>**Important**: only do this if you are absolutely certain the installer you are running is the right build.

## Enabling/Disabling Imports

The system can be set to only import certain data with a "ImportJobSettings" app-service configuration setting:

**Calls**=True;**GraphUsersMetadata**=True;**GraphUsageReports**=True;**GraphTeams**=True;**ActivityLog**=True;**WebTraffic**=True

Setting any category as "false" will mean that part is skipped.

These options are also set on the installer:

![Graphical user interface, text, application, email Description automatically generated](media/troubleshooting-forcing-schema-updates-3.png)

If you want to change them later, you can change them in the app service configuration:

![Graphical user interface, text, application, email Description automatically generated](media/troubleshooting-forcing-schema-updates-4.png)

Save configuration, and the next import cycle will skip whatever’s not enabled.

## Network Restrictions for App Service HTTPS Deployment and SQL

Some customers have firewall restrictions that limit outbound traffic. The installer needs:

- TCP 1433 to the configured SQL Server.
- HTTPS/443 to the App Service SCM endpoint: `https://<app-name>.scm.azurewebsites.net`.

The **Test configuration** function validates SQL connectivity and can auto-detect an existing SQL target. App Service content is deployed through Kudu ZIP deployment over HTTPS, so FTP control/data ports and passive-mode firewall rules are not required.

If deployment cannot reach the SCM endpoint, the install log reports an App Service HTTPS deployment error. Check DNS resolution, outbound HTTPS policy, proxy configuration, App Service public/private access, and SCM access restrictions.

For private-only deployments, run the installer from a machine connected to the configured VNet and able to resolve the private SCM endpoint.

## Storage firewall blocks the importer (`403 AuthorizationFailure`)

The solution's storage account does more than hold files. Its **Table** service holds:

- the **audit-import checkpoint**, which records the audit content blobs already imported;
- the **`AnalyticsState`** table, which holds the importer's runtime state. That includes the Graph delta tokens (among them the user import's `/users/delta` checkpoint), the "last run" stamps that pace the periodic imports, and the Teams deep-analytics authorisations.

If the storage account's network rules stop the App Service reaching that Table endpoint, the importer keeps running but degrades. On a **public install** (no private endpoints), the usual cause is a storage firewall that was tightened after the install, often by Azure Policy or a security baseline. Either of these settings does it:

- **Public network access → Enabled from selected virtual networks and IP addresses** (the firewall's default action is *Deny*);
- **Public network access → Disabled**.

### Symptoms

Search the importer's log (Application Insights traces or the WebJob log) for these lines:

```text
Blob checkpoint: could not initialise the Azure Table store (RequestFailedException: This request is not authorized to perform this operation. ...). Storage firewall/network rules rejected the Table checkpoint request (HTTP 403 AuthorizationFailure). ... falling back to in-memory ...
```

```text
User delta token store is unavailable and this process has no last committed checkpoint. Deferring user metadata/licence import rather than treating the outage as a cache miss and starting a full tenant crawl.
```

```text
Import cadence: state store read failed for '...' (...); treating as not-yet-run so the import proceeds.
```

The portal's **Health** page shows the **BlobCheckpoint** component as *Degraded*: "The audit blob checkpoint is degraded because the storage account firewall rejected the Table request (HTTP 403 AuthorizationFailure)…".

### What it breaks

| Affected | What you see |
|---|---|
| Audit-import checkpoint | Falls back to an in-memory checkpoint. That checkpoint is lost on every WebJob restart or redeploy, so the importer downloads and parses the whole audit lookback window again each time. The repair that recovers metadata after an interrupted save is also switched off. |
| User and licence import | **Deferred every cycle**, deliberately. Without its checkpoint the import would otherwise start a full crawl of the tenant, so users, licences and the Graph imports that follow them stop updating. |
| Import pacing | The "last run" stamps can't be read, so the periodic imports run as if they had never run, i.e. more often than scheduled. |
| Teams deep analytics | Teams can't be authorised, and stored authorisations can't be read. |

### `AuthorizationFailure` is a network block, not a credential problem

A 403 looks like a permissions problem, but Azure Storage's error code tells you which kind it is:

| `ErrorCode` | Meaning | Fix |
|---|---|---|
| `AuthorizationFailure` | The storage account's **network rules** rejected the request | This section |
| `AuthorizationPermissionMismatch` | The request got through, but the runtime identity lacks the data-plane role | Grant the runtime app registration **Storage Table Data Contributor** on the storage account. **Storage Blob Data Contributor does not cover tables.** |
| `AuthenticationFailed` | The key or credential was rejected | Check the `Storage` connection string, or the runtime app registration's secret |
| `KeyBasedAuthenticationNotPermitted` | Shared-key access is disabled on the account | Nothing, as long as the runtime identity has **Storage Table Data Contributor**: the importer switches to Entra ID (RBAC) automatically |

### Why allow-listing the App Service IP addresses doesn't fix it

The installer creates the App Service and the storage account **in the same Azure region**, and Azure Storage ignores IP rules for traffic from its own region:

> "IP network rules have no effect on requests that originate from the same Azure region as the storage account. Use virtual network rules to allow same-region requests."
> — [Azure Storage firewall: guidelines and limitations](https://learn.microsoft.com/azure/storage/common/storage-network-security-limitations)

So adding the App Service's outbound addresses to the storage firewall changes nothing. Same-region requests are matched by virtual-network rules only.

### Supported configurations

| Deployment | Storage networking that works |
|---|---|
| **Public install** | Public network access **Enabled from all networks**. |
| **Private install** (the installer's private networking) | Private endpoints for **both** the `blob` and the `table` sub-resources, with their `privatelink.blob.core.windows.net` and `privatelink.table.core.windows.net` DNS zones. Installers before build 1716 didn't create the `table` endpoint, so **re-run the installer** to add it to an older private deployment. |
| **Locked-down public install** (custom) | App Service **VNet integration**, with a subnet that has a `Microsoft.Storage` service endpoint, and a storage-account virtual-network rule for that subnet. |

### How to fix

1. In the Azure portal, open the solution's storage account, then **Networking**.
2. **Public install:** set **Public network access** to **Enabled from all networks** and save. If Azure Policy reverts it, raise a policy exemption for this storage account, or move to one of the stricter configurations above.
3. **Stricter networking required:** move the deployment to the installer's private networking (re-run the installer with private networking enabled), or set up VNet integration with a `Microsoft.Storage` service endpoint.
4. Run **Test Configuration** in the installer. On a public install it now warns, before anything degrades, when the storage firewall will block the importer:

   ```text
   Storage account network rules will block the importer's Table storage because the storage firewall default action is Deny ('Enabled from selected virtual networks and IP addresses'). ...
   ```

   Re-run it after your change and confirm the warning has gone.
5. Restart the **Office365ActivityImporter** WebJob, so it opens the durable checkpoint and the state table again. When it starts, the importer logs `Blob checkpoint: durable Azure Table store initialised (processed blobs persist across restarts).`, and the Health page's BlobCheckpoint component goes back to *Healthy* ("Durable Azure Table checkpoint active.").

> **The installer never loosens your storage firewall for you.** When it finds public network access *Disabled*, or a firewall default action of *Deny*, it logs a warning and leaves the setting alone ("The installer will not re-enable it automatically" / "The installer will not change the storage firewall rules automatically"), because that setting is often deliberate and enforced by policy.

## Power BI Refresh Troubleshooting

If you have an issue with some of the reports refreshing against your own database, like so:

![Graphical user interface, text, application Description automatically generated](media/reportrefresherr.png)

…you may need to remap some of the SQL views to the report.

Why this happens isn’t clear, but when creating a Power BI report from a template, references to some SQL views can get lost.

To fix this click the "transform data" button in Power BI desktop:

![A screenshot of a computer Description automatically generated with medium confidence](media/transformdata.png)

Once there, find any table that’s showing a yellow exclamation point. Click "edit settings" which will open a browser to the SQL objects in the database (tables & views).

![Graphical user interface, application Description automatically generated](media/editreportschema.png)

Select the view that’s got the same name and click "OK". You’ll have to close & apply the changes but hopefully the data refresh will now work.

## SharePoint Install Sign-in Errors

The installer signs you in to SharePoint by opening your **default web browser**. This only happens when "Track web traffic" is enabled on the Targets tab — with web tracking off, the SharePoint site list is used purely as a URL filter for the audit-log import and no sign-in is requested.

### The browser doesn't open, or the install hangs at sign-in

The sign-in reply comes back to a **loopback address** (`http://localhost` on an ephemeral port). If the installer machine blocks loopback traffic, or has no usable default browser, the sign-in never completes.

* Confirm a default browser is set and opens normally.
* Allow outbound HTTPS to `https://login.microsoftonline.com`.
* Allow loopback connections on the installer machine — see [Prerequisites → Network & firewall rules](Prerequisites#network--firewall-rules).

### `AADSTS65001`, `AADSTS7000112`, `AADSTS700016` or `AADSTS50105`

By default the installer signs in using Microsoft's built-in **SharePoint Online Management Shell** application (client ID `9bc3ab49-b65d-410a-85ad-de819febfddc`). These errors mean your tenant hasn't consented to it, has disabled it, or restricts which users may use it.

Fix it either way:

* Grant admin consent to the *SharePoint Online Management Shell* enterprise application in Entra ID, **or**
* Register your own public-client app and enter its ID in **Sign-in app ID (optional)** on the installer's SharePoint tab — see [Optional: use your own Entra ID app registration](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration).

### "Access denied" uploading or deploying the SPFx package

The signed-in account must be a **SharePoint Administrator** (or Global Administrator) to upload and tenant-deploy to the app catalog, and a **Site Collection Administrator** on every target site. Sign in with an account holding both, or perform the app-catalog step manually — see [Deploy Modern UI Extension to App Catalog](Manual%20Install%20Web%20Tracking%20and%20Config#deploy-modern-ui-extension-to-app-catalog).

If you administer the tenant as a **guest (B2B) account**, a 401/403 here usually means you were signed in against your *home* tenant rather than the target one. Set **Sign-in tenant** on the installer's SharePoint tab to the target tenant's directory ID or domain.

### `AADSTS50194` after entering your own sign-in app ID

Your app registration is single-tenant (the default for a new registration), so it can't use the shared multi-tenant sign-in endpoint. Fill in **Sign-in tenant** next to the app ID. The installer now validates this before you install, so you should only see this on an older build or a hand-edited config file.

### The SPFx package uploaded but wasn't deployed

SharePoint processes app-catalog uploads asynchronously, so a package can be accepted but not yet be deployable. The installer waits and retries for up to 50 seconds. If it gives up, the log says the app "was uploaded … but SharePoint hadn't made it available" — the package is in the catalog, so just deploy it by hand from the app catalog (tick "Make this solution available to all sites"), then re-run the installer if the per-site tracker install didn't complete.

### Classic pages aren't tracked, and the log mentions `Set-SPOsite`

The site collection has custom scripts disabled, so the installer can't register the classic-page custom action. Run:

```PowerShell
Set-SPOsite https://contoso.sharepoint.com/sites/corp -DenyAddAndCustomizePages 0
```

Modern pages are unaffected — they are tracked by the SPFx extension, which doesn't need custom scripts.

> **Older releases:** MFA used to break this stage entirely (`IdcrlException: The sign-in name or password does not match one in the Microsoft account system`) because the installer used an embedded Internet Explorer cookie login. That is fixed — MFA, Conditional Access, passkeys and FIDO2 all work with the browser sign-in. The old error and its workarounds are kept on [Legacy SPO web setup](Legacy%20SPO%20Web%20Setup#legacy-mfa-causing-sharepoint-install-errors).

## Unexpected SharePoint Page Properties

If you're not seeing the properties you're expecting for pages in SP and you've verified the page has been refreshed with the [notes](Product%20Notes#page-metadata-updates), the next step is to check the API call the tracking JS makes to read page properties.

![Page Properties API Call](media/page_props_apicall.jpg)

These are the fields that'll be sent to update for the page in question. Verify the field you're expecting is in this list.

If you can't see this request when you visit the page, you're expecting to see the field on, you should clear the "AITrackerPagesMetadataUploaded" cookie (see [product notes](Product%20Notes#page-metadata-updates)).
