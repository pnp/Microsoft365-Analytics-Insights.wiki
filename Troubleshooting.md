Here are some common issues & resolutions for getting Microsoft 365 Advanced Analytics Engine setup.

Contents:

* [General Troubleshooting](#general-troubleshooting)
* [Getting Problem Logs](#getting-problem-logs)
* [Message tracing](#message-tracing): capturing exactly what the APIs returned
* [Teams, Calls, Events Data Issues](#teams-calls-events-data-issues)
* [User Data Issues](#user-data-issues)
* [Misc errors and schema/authentication problems](#misc-errors)
* [Enabling/disabling imports](#enablingdisabling-imports)
* [Network Restrictions for App Service HTTPS Deployment and SQL](#network-restrictions-for-app-service-https-deployment-and-sql)
* [Storage firewall blocks the importer (`403 AuthorizationFailure`)](#storage-firewall-blocks-the-importer-403-authorizationfailure)
* [Power BI Refresh Troubleshooting](#power-bi-refresh-troubleshooting)
* [SharePoint installer sign-in](#sharepoint-install-sign-in-errors)
* [Unexpected SharePoint Page Properties](#unexpected-sharepoint-page-properties)
* [Upcoming optional-feature symptoms](#upcoming-optional-feature-symptoms)

## General Troubleshooting

Troubleshooting the system involves two steps:

1. Figure out which imports are working/not-working by detecting a "finished" event for each one.
2. For each import not finishing, what logs & errors are generated for it?

For step 2, start with the named section's logs and status. Temporarily isolating one import can help in an approved maintenance/test window, but record the old settings and restore them: it interrupts unrelated collection and can create coverage gaps.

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


A successful section emits `FinishedSectionImport`; a full job lap emits `FinishedImportCycle`. Expect events only for enabled work, at its cadence—not every section on every cycle:

* FinishedSectionImport - Hits import
  * FinishedImportCycle – **AppInsightsImporter**
* FinishedSectionImport - Usage reports
* FinishedSectionImport - Teams import
* FinishedSectionImport - Audit events
* FinishedSectionImport - User metadata refresh
  * FinishedImportCycle - **Office365ActivityImporter**

**User Teams apps refresh is retired**, not a missing healthy-job requirement. Optional Copilot/billing/catalog flows also have their own outcome/status records; inspect those rather than assuming a generic section completion proves their data is complete.

Check events in Application Insights:

```kql
customEvents
| where timestamp > ago(24h)
| where name in ("FinishedSectionImport", "FinishedImportCycle")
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

If the imports finish but the data looks wrong, [message tracing](#message-tracing) shows you exactly what the APIs returned.

## Message tracing

*An optional diagnostic, off by default. Only the **Office365ActivityImporter** web job uses it.*

Message tracing saves the API responses the importer receives that match a pattern you set, such as every response that contains a particular app ID, byte for byte, to a blob container in the solution's storage account. Use it when you need to see exactly what Microsoft returned, for example: *does any audit record mention our app, and what exactly does it say?*

It's for short investigations. The captures are verbatim and can contain personal data, so switch it on, capture what you need, then switch it off and delete them. See [Message tracing and privacy](#message-tracing-and-privacy).

### Turning message tracing on and off

1. On the solution's **App Service → Environment variables → App settings**, add `MessageTraceMatch` with your pattern, for example `*00000000-0000-0000-0000-000000000000*` to capture every response that contains that app ID. The other settings are optional: see [Configuration reference → Message tracing](Configuration%20Reference#message-tracing-optional-diagnostics).
2. Save. Saving app settings restarts the web app and its web jobs, and the importer reads the settings as it starts. It then logs a warning that tracing is on: see [How you can tell message tracing is on](#how-you-can-tell-message-tracing-is-on).
3. Let the importer run until the responses you want have come through. Captures appear in the container as they're saved.
4. To turn it off, delete `MessageTraceMatch` (or empty it) and save. Re-running the installer doesn't turn it off, because the installer keeps app settings it doesn't manage.

### Writing message tracing patterns

- A pattern is matched against the **whole response body**, as raw JSON text. To find text anywhere in a response, put `*` at both ends, as in `*contoso-app*`. Without them, a pattern only matches a response that is exactly that text.
- `*` matches any run of characters, including none, and `?` matches exactly one character. Matching ignores case.
- Separate several patterns with `;`. A response is saved if any of them matches.
- Every pattern needs at least **four characters that aren't `*` or `?`**, so a mistyped pattern can't capture everything. If any pattern breaks this rule, tracing stays off: the importer logs a warning, Service health shows it, and the imports carry on as normal.
- Match on something that appears as it is in the JSON, such as an ID, a user principal name or a distinctive name. JSON can escape some characters, such as quotes and backslashes, so a pattern that contains them may not match.

### What message tracing captures, and what it never does

It inspects the JSON responses the **Office365ActivityImporter** web job receives from:

- the **Office 365 Management Activity API**: the audit records it imports;
- **Microsoft Graph**: users, groups, Teams, calls, Copilot file and meeting details, the Microsoft 365 usage reports and the other Graph calls the importer makes;
- the other Microsoft APIs it calls the same way, such as the Power Platform licensing API and Azure Cost Management for [agent costs](Agent%20Costs).

It never captures:

- anything from the **AppInsightsImporter** web job or the web app;
- responses that aren't JSON, such as the Copilot usage reports, which Microsoft Graph normally returns as CSV files;
- sign-in (token) responses, Azure Key Vault responses, or any response that contains an access or refresh token;
- **Copilot AI interaction history.** Prompt and response text is never stored, by this or anything else in the solution.

A capture is the **whole response**, not just the part that matched. One Activity API response can hold thousands of audit records about many people.

### Where the captures are saved

- **Container:** `message-traces` (change it with `MessageTraceContainer`), in the storage account named by the `Storage` connection string. It's private, and it's created the first time something is saved.
- **Blob name:** the UTC capture time, the source and a unique ID, in date folders, such as `2026/10/04/134502123-graph-<id>.json`. The source is `activity-api` for the Management Activity API, `graph` for Microsoft Graph and `azure-management` for Azure Cost Management; for any other API it's the API's host name, with dots turned into hyphens.
- **Content:** the response body exactly as received, with its content type.
- **Metadata** (URL-encoded): `capturedUtc`, `method`, `requestUrl`, `statusCode`, `contentType` and `matchedPattern`. Query parameters that look secret, such as `sig`, `code`, `token` or `key`, are removed from the URL. The request's own body and headers aren't saved.

The importer reaches the storage account as it does for its runtime state: with the key or SAS in the `Storage` connection string, or as the runtime service principal if the account refuses that or the connection string has none. The service principal then needs **Storage Blob Data Contributor**, which the installer already assigns on the solution's resource group (see [Prerequisites → Azure RBAC roles](Prerequisites#azure-rbac-roles-data-plane)).

### Message tracing limits

| Limit | Default | What happens |
|---|---|---|
| Response size: `MessageTraceMaxBodyBytes` | 32 MB | A larger response is skipped. You can raise it to at most 256 MB; a higher value is treated as 256 MB. |
| Captures per hour: `MessageTraceMaxPerHour` | 500 | Once this many have been saved in a clock hour (UTC), further matches are dropped until the next hour. The count is per running importer. The importer logs a warning the first time this happens in each hour. |
| Upload queue (fixed) | 100 captures or 256 MB waiting | If uploads can't keep up, further matches are dropped. |

Tracing never makes an import fail because of a limit, a full queue or a failed upload. Captures are uploaded by a background worker. Skipped or dropped captures and failed uploads are counted, the import carries on, and the importer logs a warning about failed uploads at most every five minutes. If storage can't be used, [Service health says so](#how-you-can-tell-message-tracing-is-on) and the importer stops collecting new matches for 10 minutes. That covers a container that can't be opened, and storage refusing or failing a save after it opened: for example access is refused or shared-key access was turned off, the service principal lacks or lost *Storage Blob Data Contributor*, the container was deleted while tracing was on, a firewall, private endpoint or DNS problem blocks the storage account, or the service keeps failing. Matches during the pause count as *dropped*. After it, the next match opens the container again, which re-creates it if it was deleted and falls back to the runtime service principal (RBAC) if the key is refused. A save rejected only for itself (a `400`) just counts as *failed* and changes nothing else. The one failure tracing can pass on isn't new: if the connection drops while a response is being read, that request fails with the same kind of error the import would have hit without tracing, and the importer's usual retry applies.

**What it costs while it's on.** Every JSON response is held in memory and checked against your patterns, so the importer uses somewhat more memory and CPU. When `MessageTraceMatch` isn't set, nothing is inspected.

### How you can tell message tracing is on

- At start-up the importer logs a warning: *"MESSAGE TRACING IS ENABLED: every API response that matches '…' is saved in full to blob container '…' in the solution's storage account. These responses can contain personal data. Remove the MessageTraceMatch app setting to turn it off."*
- After every import cycle it logs *"Message tracing summary: saved=…, dropped=…, failed=…, queued=…"*. The first three are totals since the importer started; *queued* is what's still waiting to upload.
- **Administration → Service health** shows a **Message tracing** component (*Seguimiento de mensajes* in Spanish):

  | Status | When |
  |---|---|
  | **Degraded**: tracing is enabled | For as long as tracing is on and saving works; the importer reports it again every cycle. It also makes the overall status Degraded. That's a deliberate reminder, not a fault. |
  | **Degraded**: configuration is invalid | `MessageTraceMatch` is set, but a pattern was refused, so tracing is off. |
  | **Degraded**: can't save to Azure Blob storage | At start-up: `MessageTraceMatch` is set, but there's no `Storage` connection string or the container name isn't valid, so tracing is off. While running: the container couldn't be opened, or storage refused or failed a save, so nothing is being saved; this replaces the *enabled* state until the container opens again. |
  | No row | Tracing is off. The importer reports *"Message tracing is off."* as Healthy, which replaces any earlier Degraded status, and Service health doesn't list it. An install that never uses tracing has no Message tracing row. |

  In each Degraded case the importer's warning in the log says what's wrong. When storage is the problem, at start-up or later, Service health says: *"Message tracing is requested but can't save to Azure Blob storage, so no responses are being saved; imports continue normally. Check the Storage connection string, the blob container name, network access to the storage account and the Storage Blob Data Contributor role."*

To find these lines in Application Insights:

```kql
traces
| where message contains "message tracing" or message contains "MessageTrace"
| project timestamp, severityLevel, message
| order by timestamp desc
```

### Message tracing and privacy

- Captures are **verbatim API responses**, so they can contain personal data: names, email addresses and IP addresses in audit records and user profiles and, if those imports are on, Teams channel messages and sent-email subjects, recipients and bodies. A request URL in the metadata can include a person's sign-in name. Treat the container like the analytics database.
- Keep it short and narrow: switch tracing on for as little time as you can, with patterns as specific as you can make them.
- Consider a [lifecycle management rule](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview) that deletes the container's blobs after a few days.
- When you've finished, remove `MessageTraceMatch` **and** delete the container. Removing the setting doesn't delete what was saved.
- Anyone who can read the storage account's blobs, with its keys or a role such as *Storage Blob Data Reader*, can read the captures.
- Your patterns aren't secret: the start-up warning names them, so they appear in the web job log and Application Insights, and each capture's metadata records the one that matched. Don't use a pattern that is itself sensitive, such as a person's email address, unless that's acceptable there. The response bodies themselves never go to Application Insights.
- Remove personal data before you attach a capture to a GitHub issue.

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

**Older builds** could abort with `FATAL ERROR: No org URLs found in database!`. Current builds continue non-SharePoint workloads when **`dbo.org_urls`** is empty and treat SharePoint/OneDrive audit data as out of scope.

For missing SharePoint activity, configure the genuine intended site roots and `exact_match` behavior; do not insert a dummy row merely to get Copilot/Power Platform to run. See [URL scope](Manual%20Install%20Web%20Tracking%20and%20Config#configure-filtered-urls).

### No Logging in Application Insights

If importer telemetry is absent, inspect its WebJob log under `C:\home\data\jobs\continuous` and its configured Application Insights connection. A model/schema mismatch can prevent startup before logging initialises, but absent telemetry alone does not establish that cause. Verify the matching build's schema and the first exception.

## User Data Issues

### New users and user changes stop arriving (expired user delta token)

**Affects:** builds without the fix for [#664](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/664), which is every stable build up to and including 1843, when the user import's checkpoint was kept in **Azure Cache for Redis**. Without Redis, those builds held the token in memory, so every user import read the full user list and the token could never get old. The fix shipped in Stable build 1846, which keeps the checkpoint in the solution's `AnalyticsState` Azure table instead.

**Symptoms**

* New Entra users are not imported. A user can still appear as a basic row created from their activity, but with no department, job title, office, manager or Entra object ID.
* Changes to existing users stop arriving: department, job title, office, manager, company, country, state, postal code, usage location and mail. Every breakdown by department or organisation freezes on the day the token stopped working.
* Nothing looks wrong: every run still records a `FinishedSectionImport` event for **User metadata refresh**.

**Log signature.** Every user import writes this error (the token, date and IDs vary):

```text
Got HTTP exception calling https://graph.microsoft.com:443/v1.0/users/delta?$select=...&$expand=manager&$deltatoken=<token>: ... 400 ... Response body: {"error":{"code":"Request_UnsupportedQuery","message":"DeltaLink older than 30 days is not supported.", ...}}
```

followed by `User import - read 0 updated users from Graph API, using last delta.` That second line on its own is normal: it also appears when nothing changed in the tenant between two runs. What identifies this problem is **the same `/users/delta` error on every run**. To check, run this query against the deployment's Application Insights:

```kusto
traces
| where timestamp > ago(30d)
| where severityLevel == 3
| where message contains "/users/delta" and message contains "Request_UnsupportedQuery"
| summarize runs = count(), first_seen = min(timestamp), last_seen = max(timestamp)
```

On a build with the fix, expect at most one hit each time a token expires, immediately followed by the recovery warning shown below. A hit on every run means the build does not have the fix.

**Cause.** The user import keeps a Microsoft Graph delta token, so each run reads only what changed since the last one. Graph stops accepting a token once it is too old. In practice `/users/delta` answers `400` with error code `Request_UnsupportedQuery`; the documented forms are `410 Gone` and the error code `syncStateNotFound`. A token only gets that old when the user import has not completed for weeks: the import was switched off (`GraphUsersMetadata`), the web-job was stopped, or runs kept failing. Builds without the fix never discarded a refused token, and the stored token had no expiry, so the stall carried on indefinitely — even after whatever stopped the imports had been fixed.

**Fix: upgrade.** Builds with the fix recover without any admin action, in the same run: they discard the refused token and read the full user list again, which also catches up on everything that was missed. Expect this sequence:

```text
User import - Microsoft Graph rejected the stored /users/delta token (HTTP 400 (BadRequest), Graph error code 'Request_UnsupportedQuery'): it has expired, or Graph has reset synchronisation. Discarding the token and reading the full user list again in this run, which also catches up on every change made while it was unusable.
Cleared persisted user delta token.
User import - read 12,345 users (all) from Graph API
```

That run reads every user, like a first install, so on a large tenant it takes longer than a normal run.

On builds with the fix you can also force a full read yourself, with **Administration → User import → Clear checkpoint**. The page also shows whether a checkpoint is stored and when the user import last completed. See [Web portal → User import](Web%20Portal#user-import).

Any other failure — `401`, `403`, `429`, `5xx` or a timeout — keeps the token, because it says nothing about the token's age. Instead the run is reported as not finished: it logs `User import - the /users/delta read stopped on page ...`, then `User import - NOT moving the user checkpoint forward: ...` and `User metadata refresh did not complete successfully; it will be retried on the next cycle.`, records no `FinishedSectionImport` event, and is tried again on the next cycle.

**On a build without the fix, upgrade.** Until you can, delete the stored token: the next run then reads the full user list, exactly as a first install does, and catches up. Those builds kept it in Azure Cache for Redis, database 0, under the key `UserDeltaCode-<tenant-id>-v2` (`UserDeltaCode-<tenant-id>` on Stable 1830 and earlier), where `<tenant-id>` is the Entra tenant GUID in lower case with hyphens. The first user import after upgrading from such a build reads every user once anyway, because the checkpoint moves to Azure Table storage and its old value isn't carried over.

### A person shows as unlicensed (or licensed) when they shouldn't

**Symptoms.** Copilot Adoption or Licence Activity lists someone as unlicensed who holds the licence in the Microsoft 365 admin center, or the other way round.

There are several different causes, and a "last updated" date alone can't tell them apart. Open **Administration > User data lookup** for the person (or **Troubleshoot this person** from the report's list), and work down the diagnostics. They are unreleased: see [User licence diagnostics](User%20Licence%20Diagnostics) for every field and the refresh's rules.

1. **Compare with Microsoft Graph.** This reads the person's licences from the directory now.
   * *Only in directory*: the database is behind. Check **How fresh are the stored licences?** If the user import is off or overdue, fix that first (see the Health page). Otherwise use **Refresh this person from the directory** and watch it finish.
   * *Only in database*: the licence was removed in Entra after the last licence refresh. A refresh corrects it.
   * *Match*: the stored data is right, so the cause is how the report reads it. Go to step 2.
   * *Cannot tell*: the directory's answer was incomplete (for example a missing permission), or several SKUs share one product name. Nothing will be removed on an incomplete answer.
2. **Why does a report count this person this way?** This re-runs the report's own rule for this one person.
   * A *rolling* period uses the licences stored now: someone whose licence was removed yesterday counts as unlicensed for the whole period.
   * A *past* period uses licence history, which only knows when a refresh *observed* a change, and nothing from before history tracking began.
   * A *what-if seat selection* on the report changes which licences count.
3. **Copilot seat rules and catalogue.** If the person's Copilot comes through a SKU the rules don't count, it's listed as *Rules and catalogue disagree*. The rules are not changed from the portal. Test the effect with a what-if seat selection on Copilot Adoption, and report the SKU so a later build can classify it.
4. **Import scope.** Someone outside the [user scope](Web%20Portal#user-scope) is not stored, so no report can count them. While the scope can't be resolved, live reads and refreshes are unavailable rather than guessed.

**After a refresh**, the reports show the corrected licence without waiting for their caches. A refresh that found nothing to change still records the person as confirmed, which the next look at the page shows as *Last confirmed for this person*.

**Not a fix for the whole tenant.** If many people are wrong, the cause is the user import, not individual records: check the Health page and the [expired user delta token](#new-users-and-user-changes-stop-arriving-expired-user-delta-token) section above, and use **Administration > User import** to read every user again.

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


Once there, find any table that’s showing a yellow exclamation point. Click "edit settings" which will open a browser to the SQL objects in the database (tables & views).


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


These are the fields that'll be sent to update for the page in question. Verify the field you're expecting is in this list.

If the expected metadata request is absent, first confirm the tracker is loaded, then review/clear **`AITrackerPagesMetadataUploaded` local storage** for that site origin and revisit (see [Product notes](Product%20Notes#page-metadata-updates)).

`AITrackerPagesMetadataUploaded` is **browser local storage**, not a cookie. Clear that entry under Developer Tools → Application/Storage → Local storage for the site's origin, then revisit after verifying the tracker is loaded. Do not share the raw property response: it can contain site URLs, IDs, page content and user-authored values.

## Upcoming optional-feature symptoms

| Symptom | Check/remedy |
|---|---|
| Copilot Adoption returns `copilotAdoptionSettingsUnavailable` / 503 | Check `Storage`, Table DNS/network and runtime permissions. The ten-second storage deadline includes opening/reads/writes; unreadable settings refuse even a cached report. Do not bypass it with different/default scores |
| Score-settings save times out | Restore Table access, then **read current settings/history before retrying**; the write may have completed. Reload the current version, not the old form |
| Admin cannot switch a global filter off | Both **Administration and See PII** are now required; an old bypass cookie does not grant either |
| Entire licence workload is **Unknown** | Use [coverage diagnostics](Licence%20Activity#diagnosing-an-entire-service-shown-as-unknown), not a zero-usage interpretation |
| Billing says connection required/reconnect needed | Follow [delegated connection setup](Agent%20Costs%20Setup#consumption-connect-the-billing-administrator), exact callback/consent/account/Table checks |
| Billing user rows were read but the user phase failed | Check its SQL write error. Rows read are not successful persistence; a completed empty phase can legitimately succeed. A later agent/resource failure does not reverse a completed user phase |
| Prompt-category report is empty | Verify history import, durable opt-in/backend, immutable selected version, caps/failures and **ten distinct people per group**. Audit is not the text source; old discarded prompts are not automatically recategorised |
| Copilot Reports tab is missing in a history-only deployment | Deploy the matching updated portal/API and verify the interaction-history import is enabled. Audit need not be enabled; this navigation fix does not grant categorisation consent |
| Leadership is pending/stale/suppressed | Keep the importer running, check cached status, current direct membership and the small cohort/complement floor; See PII does not waive suppression |
| Catalog reports failed / usage not reported | Check Agent 365 licence, `CopilotPackages.Read.All` consent/global cloud and last completed snapshot; missing metrics are not zero/billing |

For deployment failures, distinguish SCM transport/authentication from the standalone script's required **ARM read/stop/start** rights and explicit resource-group/subscription target. A profile can upload but cannot by itself perform those management operations; rerun partial extraction with the same build after resolving the cause.
