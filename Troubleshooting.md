<a id="guide-topics"></a>
**In this section:** [Message Tracing](Message%20Tracing) · [User Import Troubleshooting](User%20Import%20Troubleshooting) · [SQL Upgrade Troubleshooting](SQL%20Upgrade%20Troubleshooting) · [Storage Firewall Troubleshooting](Storage%20Firewall%20Troubleshooting)

Here are some common issues & resolutions for getting Microsoft 365 Advanced Analytics Engine setup.

Contents:

* [General Troubleshooting](#general-troubleshooting)
* [Getting Problem Logs](#getting-problem-logs)
* [Message tracing](Message%20Tracing#message-tracing): capturing exactly what the APIs returned
* [Teams, Calls, Events Data Issues](#teams-calls-events-data-issues)
* [User Data Issues](#user-data-issues)
* [A Microsoft Graph page has no value collection](#a-microsoft-graph-page-has-no-value-collection)
* [Usage report and sent-email issues](#usage-report-and-sent-email-issues)
* [Web traffic import issues (Application Insights)](#web-traffic-import-issues-application-insights)
* [Web portal messages](#web-portal-messages)
* [Misc errors and schema/authentication problems](SQL%20Upgrade%20Troubleshooting#misc-errors)
* [Enabling/disabling imports](#enablingdisabling-imports)
* [Network Restrictions for App Service HTTPS Deployment and SQL](#network-restrictions-for-app-service-https-deployment-and-sql)
* [Storage firewall blocks the importer (`403 AuthorizationFailure`)](Storage%20Firewall%20Troubleshooting#storage-firewall-blocks-the-importer-403-authorizationfailure)
* [Power BI Refresh Troubleshooting](#power-bi-refresh-troubleshooting)
* [SharePoint installer sign-in](#sharepoint-install-sign-in-errors)
* [Unexpected SharePoint Page Properties](#unexpected-sharepoint-page-properties)
* [Optional-feature symptoms](User%20Import%20Troubleshooting#optional-feature-symptoms)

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

A successful section emits `FinishedSectionImport`, with how long it took; a full job lap emits `FinishedImportCycle`, with the total time taken. Expect events only for enabled work, at its cadence—not every section on every cycle:

* **AppInsightsImporter**
  * FinishedSectionImport - Hits import, plus Hit updates, Searches, Page updates and Clicks when a day had any
  * FinishedImportCycle - **AppInsightsImporter**
* **Office365ActivityImporter**
  * FinishedSectionImport - User metadata refresh
  * FinishedSectionImport - Copilot usage reports
  * FinishedSectionImport - Agent 365 package catalog
  * FinishedSectionImport - Teams import
  * FinishedSectionImport - Sent emails import
  * FinishedSectionImport - Copilot interaction history import
  * FinishedSectionImport - Audit events import
  * FinishedSectionImport - Usage reports (once a day, in the background, so it can arrive after the cycle's own event)
  * FinishedImportCycle - **Office365ActivityImporter**

**User Teams apps refresh is retired**, not a missing healthy-job requirement. Optional Copilot/billing/catalog flows also have their own outcome/status records; inspect those rather than assuming a generic section completion proves their data is complete.

A section that fails sends no `FinishedSectionImport`, so its absence doesn't say why. From Stable 1856 each step of a cycle (the audit-log import, the Graph import and each of its sections, the cost imports and so on, and the App Insights web-traffic import) also sends an `ImportStage` event when it ends, including when it fails, with the outcome and the kind of failure. The heartbeat shows which step is running now. See [Reading an importer log export](Monitoring#reading-an-importer-log-export).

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

If the imports finish but the data looks wrong, [message tracing](Message%20Tracing#message-tracing) shows you exactly what the APIs returned.

## Teams, Calls, Events Data Issues

This data is all imported by the "Office365ActivityImporter" web-job. Each cycle runs in this order, skipping whatever isn't switched on or isn't due yet:

1. **Teams calls.** The web-job listens to the calls Service Bus queue all the time, separately from the cycle.
2. **The Graph import:** user metadata, Copilot usage reports, the Agent 365 package catalog, Teams (teams, channels, owners, members and tabs, plus deep analytics of channel messages for authorised Teams: keywords, sentiment and languages), sent emails, and Copilot interaction history.
3. **The audit log** (Office 365 Management Activity API): SharePoint, Copilot, Power Platform and DLP events, as enabled.
4. Agent and Copilot costs, the Copilot Adoption leadership group, and the [placeholder-user cleanup](#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading).
5. **The Microsoft 365 usage reports**, including Teams user activity and device usage, once a day. They start in the background at the end of the cycle, so the next cycles don't wait for them.

<a id="no-teams-channels-or-membership-data-fixed-in-the-next-release"></a>
### No Teams, channels or membership data (fixed in Stable 1856)

> **Fixed in [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856)** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

**Affects:** Stable builds 1626 to 1854 with `GraphTeams` switched on. See [Known issues → Teams data stopped importing](Known%20Issues#teams-data-stopped-importing-from-stable-build-1626).

**Symptoms**

* The Teams crawl writes nothing new: no new rows in `team_membership_log`, `team_owners` or `teams_channel_tabs_log`, and no new deep-analytics channel statistics for authorised Teams.
* The Teams **usage reports** (`teams_user_activity_log`, `teams_user_device_usage_log`) still arrive, because they come from the Microsoft 365 usage reports, not from the crawl.
* Nothing looks wrong: the crawl reports success, with no error.

**Cause.** Stable build 1626 moved the importer to a newer Microsoft Graph SDK. That SDK returns the list of workloads provisioned on each Microsoft 365 group (`resourceProvisioningOptions`, which contains `Team` for a group with a Team) in a different place. The importer kept looking in the old place, so it decided that no group had a Team, and crawled none.

**After upgrading to the fix**

* The first Teams crawl reads **every** Team in the tenant again, so on a tenant with many Teams it takes far longer, and makes far more Microsoft Graph calls, than the crawls you have been seeing. It logs `Teams import: resolving members against <N> known user(s).` and then `Loading & saving to SQL <N> groups/teams over <N> threads...`, where `<N> groups/teams` is how many Teams it found.
* Each crawl records a snapshot for the day it runs, so the days it missed stay empty. Nothing can recreate them.
* If the same fault ever comes back, it is no longer silent. The importer logs this warning, and doesn't count the Teams import as run, so it is tried again on the next cycle:

  ```text
  Teams import: Graph returned <N> group(s) but none of them reported its provisioned workloads ('resourceProvisioningOptions'), so no Team could be identified and none will be imported this cycle. Unless the tenant genuinely has no Microsoft 365 groups, this is an importer fault, not a tenant without Teams.
  ```

  The installer's **Test configuration** checks the same thing: it now reads one Team's channels, and reports `Successfully verified Graph API for Teams: found a Team and read its channels.` only when it could.

**One bad Team no longer stops the crawl.** From 1856, a Team that can't be loaded or saved, or an owner, member or reactor that Microsoft Entra ID can't find (a deleted account, or an app that owns the group), is logged and skipped, and the other Teams carry on. Look for these lines:

| Log line | What it means | What to do |
|---|---|---|
| `Team '<name>': <N> member(s) weren't found in Entra ID (deleted, or not a user account), so their membership isn't recorded.` | Information only. A reaction by someone Entra ID can't find is still counted, against *Unknown User*. | Nothing. |
| `Teams import: <N> of <M> Team(s) couldn't be loaded or saved this cycle and will be tried again next cycle (most common: <failure>); the error for each is logged above. The other Teams were imported.` | Some Teams failed. Each failure is logged just before this line, starting `Couldn't load team from Group` or `Couldn't save Group`. | Read the error for each Team. Those Teams are retried at the next Teams crawl. |
| `Teams import: all <N> Team(s) failed to load or save this cycle - most likely an outage rather than a problem with any one Team (the error for each is logged above; most common: <failure>). The Teams import is not counted as run, so it is tried again later, after a back-off that grows from one hour up to the normal interval.` | Every Team failed, which usually means Microsoft Graph or SQL was unavailable. | Check the errors logged before it. Nothing to do if they were transient: the Teams import is retried after a back-off, starting at one hour. |

### Teams deep analytics: when a Team's authorisation is kept or removed

> **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

Each Team authorised on **Administration → Teams permissions** has a stored delegated refresh token (see [Portal permissions → Teams deep analytics](Portal%20Permission%20Verification#teams-deep-analytics-delegated-graph-permissions)). Builds before 1856 deleted that token on many failures that had nothing to do with it: Microsoft Entra ID being unreachable or throttling, a Graph outage, or the importer's own client secret having expired. An administrator then had to authorise the Team again. From 1856, the token is deleted **only** when there's evidence that the token itself is no good:

| What happened | The stored token is | Log line |
|---|---|---|
| Entra ID says the refresh token is expired or revoked (`invalid_grant`, with codes such as `AADSTS70008`, `AADSTS700082`, `AADSTS50173`, `AADSTS50132` or `AADSTS65001`) | **Deleted.** Authorise the Team again. | `Entra ID no longer accepts the refresh token read for Team '<name>' (...)`, then `Deleted the refresh token stored for Team '<name>'. Authorise the Team again on the Teams permissions page to resume its deep analytics.` |
| A sign-in policy blocks silent use of the token: Conditional Access (`AADSTS53000`-`AADSTS53999`), MFA required, a compliant device required, a password expiry, or a sign-in frequency rule | **Kept.** It works again once the policy allows it. | `Got error ... trying to get access token for Team '<name>' (... - a sign-in policy (Conditional Access, MFA, a compliant device, password expiry) is blocking silent use of the Team's authorisation. The token is kept and works again once the policy allows it: exclude the importer's sign-in from the policy, or authorise the Team again in a way that satisfies it). Keeping its refresh token; this is retried next cycle.` |
| `invalid_grant` for a reason this build doesn't recognise | **Kept**, on the safe side. | `... not a reason this version recognises as a dead token, so the token is kept; if this repeats, authorise the Team again` |
| The importer's own app credential is refused (`invalid_client`) | **Kept**. | `... the importer's own app credential was rejected: check its client secret or certificate hasn't expired` |
| Entra ID unreachable, a timeout, throttling (`429`) or a server error | **Kept**. Retried next cycle. | `... Keeping its refresh token; this is retried next cycle.` |
| Graph refuses an access token that was minted only moments earlier, or refuses to let the person read a standard channel of the Team (`403`) | **Deleted.** The person whose token it is can't read this Team any more. | `Couldn't get channel messages via cached token for Team '<name>': '<error>'.`, then the *Deleted the refresh token* line above |
| A private or shared channel the person isn't a member of (`403`), or a channel deleted since the crawl listed it (`404`) | **Kept.** Only that channel is skipped. | `Skipping <type> channel '<channel>' on Team '<team id>' this cycle: ... The person who authorised the Team can't read it, or it was deleted. Its delta token is left alone and the Team's other channels are still read.` |
| Any other failure part-way through a Team's channels | **Kept.** Channels already read are saved; the rest are read next cycle. | `Couldn't finish reading channel messages for Team '<name>' this cycle: ... Its authorisation is kept: the channels already read are saved and the rest are read next cycle.` |

Also from 1856:

* **Long channel reads carry on.** A delegated access token lasts about an hour, and reading one very busy channel can take longer. The importer now renews the access token five minutes before it expires (`Renewed the Team's access token before it expired; the channel read carries on.`). An access token refused part-way through is replaced, and counts against the Team's authorisation only if its replacement is also refused within five minutes of being minted.
* **Authorisations no longer lapse after about 90 days.** Each time Entra ID issues a new refresh token, it is stored: `Stored the renewed refresh token for Team '<name>'.`
* **Authorising a Team again during a crawl is safe.** A token is deleted only if it is still the one the crawl read. If an administrator authorised the Team again in the meantime, the new authorisation is kept: `Kept the refresh token stored for Team '<name>': the Team was authorised again while this crawl ran, and only the token the crawl read was refused. The new authorisation is used next cycle.`

### No Calls Data in Database

If you have no records in the "call_records" table, this could be for any number of reasons.

Call records are pushed from Graph into the solution via a webhook notification & a subscription, all of which should be created automatically. From the webhook, the call JSon is added to a service-bus queue & then picked-up by the importer web-job.

If call records aren’t being imported into SQL, you need to:

* Verify the Graph webhook is available.
  * In the web portal, go to **Administration → Service configuration → Teams calls**.
  * Select **test webhook with validation POST** to simulate a web-hook call.


* Verify the subscription for Graph calls is created.
  * In Application Insights, log analytics: run this query:
    * To see if the webhook subscription was created ok from the importer web-job:

```kql
traces | where operation_Name == "Office365ActivityImporter" and message contains "[Calls Webhook]"
```

Every line about the subscription starts `[Calls Webhook]`: `Created subscription id '<id>' …`, `Renewed subscription id '<id>' … New expiry: <time>.`, and, from Stable 1856, the replacement lines described in [The calls webhook no longer sends the client secret](#the-calls-webhook-no-longer-sends-the-client-secret).

If you want to see webhook subscription failures:

```kql
traces
| where operation_Name == "Office365ActivityImporter" and message contains "[Calls Webhook] Couldn't"
```

To see if the webhook has been called (which will add them to the service-bus queue for calls):

```kql
traces
| where operation_Name == "CallRecordWebhookController"
```

Check the calls importer's processing of the service-bus queue. It runs inside the importer web-job, but logs under its own operation name:

```kql
traces
| where operation_Name == "Office365CallsImporter"
```

This data will tell you where in the chain the call records are failing.

**Note**: it can take 15-20 minutes for a call webhook to trigger, after a call.

#### Calls that fail to import: retries, pauses and dead-letters

> **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

**Large meetings are now complete.** Microsoft Graph returns a call record's sessions (one per connected participant) at most 60 at a time. Builds before 1856 read only the first 60, so a larger meeting was saved without the rest of its attendees. From 1856 the importer follows Graph's continuation links until it has every session, up to 500 pages (30,000 sessions). If any page of sessions can't be read, the call isn't saved at all, rather than saved with attendees missing, and it is retried as below.

**How a failed call is retried.** Builds before 1856 handed a failed call notification straight back to Service Bus, which redelivered it at once. After the queue's ten deliveries it was dead-lettered, so a SQL failover lasting a minute or two could lose every call that arrived during it. From 1856 the importer re-queues a copy of the notification to arrive later instead, after 1, 2, 4, 8 ... minutes, at most an hour apart, and logs a warning:

```text
CallImport outcome: call='<call id>' outcome=Retry:Transient failure=<failure code> elapsedMs=<n>. Not imported (Transient; failed attempts used: 1 of 10 for this call, 0 of 30 outage-type). Retry 1 queued for <time>. Last error: <error>
```

Each attempt to import a call ends with one line starting `CallImport outcome:`, with the call ID in `call='...'` and the outcome in `outcome=...`: `Saved`; `NotSaved:<reason>` when the call was read but deliberately not stored, for example `NotSaved:OutOfScope` when nobody on it is in `UserGroupsFilter`, or `NotSaved:OrganiserNotResolved` when its organiser isn't a user of this tenant; `Retry:Transient` or `Retry:Systemic` (outage-type) as above; or `DeadLettered:<reason>`, below.

The re-queued copy carries its retry count in Service Bus message properties whose names start `CallImport`, such as `CallImportRetries` and `CallImportLastError`. Because the importer now **sends** to the calls queue as well as reading from it, its runtime principal needs both, which **Azure Service Bus Data Owner** already gives (see [Prerequisites → Azure RBAC roles](Runtime%20Permissions#azure-rbac-roles-data-plane)).

**Outages pause the queue.** Some failures usually affect every call: SQL can't be reached, or Graph refuses the app (`401`/`403`), throttles it (`429`) or is unavailable (`503`/`504`). When two different calls fail that way within five minutes, with no call saved in between, the importer stops taking calls off the queue for a minute, then 2, 4 ... up to 15 minutes while the outage lasts, so the backlog waits in the queue instead of using up its retries:

```text
Teams calls import paused for 1 minute(s): more than one call has failed in a way that usually affects every call - most recently call '<call id>' (<error>). Queued calls wait in the queue meanwhile, instead of each failing and using up its retries.
```

When a pause ends, one call is let through to test the way (`Teams calls import paused: trying message '<message id>' to see whether calls import again.`). The queue resumes once a call is saved: `Teams calls import resumed: a call was saved after the pause.`

**Dead-letter reasons.** A notification that can never be imported, or has run out of retries, is dead-lettered with one of these reasons, which you can see in the Azure portal's Service Bus Explorer on the queue's dead-letter sub-queue. The importer also logs an error, `CallImport outcome: call='<call id>' outcome=DeadLettered:<reason> failure=<failure code> elapsedMs=<n>. Dead-lettering ServiceBus message ID '<message id>': <description>` (for a message with no readable call, `call='(unknown)'` and no `failure` or `elapsedMs`).

| Reason | Meaning |
|---|---|
| `InvalidCallNotification` | The message isn't a Microsoft Graph change notification. |
| `MissingCallId` | The notification names no call. |
| `CallImportNotRetryable` | Retrying can't help, for example the call's session paging ran away or pointed somewhere it must not. |
| `CallImportRetriesExhausted` | 10 failed attempts for a reason about this call. |
| `CallImportSystemicRetriesExhausted` | 30 failures of the outage kind. If other calls imported meanwhile, the problem is with this call. |
| `CallImportRetryWindowExpired` | Still not imported 3 days after its first failure. |
| `NoOrganiserIdentity` | Microsoft Graph returned the call record without an organiser (neither `organizer_v2` nor `organizer`) on every attempt, so it couldn't be saved. Each attempt also logs a warning, `Call record '<call id>' has no organiser identity in the payload ...`. If every call does this, Graph's call record format has changed: report it as a GitHub issue. |

*Replaying dead-lettered calls:* after fixing the cause of an outage, put the dead-lettered calls back on the queue with the importer's `--replayCallDeadLetters` mode (since Stable 1856, same PR). See [Replaying the Teams calls dead-letter queue](Replaying%20the%20Teams%20calls%20dead-letter%20queue).

To find these events in Application Insights:

```kql
traces
| where timestamp > ago(7d)
| where operation_Name == "Office365CallsImporter"
| where message startswith "CallImport outcome:" or message startswith "Teams calls import"
| extend CallId = extract(@"call='([^']+)'", 1, message), Outcome = extract(@"outcome=([^ .]+)", 1, message)
| project timestamp, severityLevel, CallId, Outcome, message
| order by timestamp desc
```

Add `| where Outcome startswith "Retry" or Outcome startswith "DeadLettered"` for just the failures.

#### The calls webhook no longer sends the client secret

> **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)). This changes what happens when you upgrade to 1856 from an earlier build, and asks you to **rotate the runtime app registration's client secret afterwards**.

**What changed.** Graph sends every call notification to the webhook with the `clientState` value the subscription was created with, and the webhook only accepts notifications that carry the expected one. That is the webhook's only authentication, because Graph has to be able to reach it anonymously. Builds before 1856 used the runtime app registration's **client secret itself** as the `clientState`, so the secret travelled in every notification Graph sent and was stored in every message on the calls queue and its dead-letter queue. From Stable 1856:

* `clientState` is a one-way value derived from the client secret: an HMAC-SHA256, keyed by the secret, of the tenant and app IDs. It is 43 characters, can't be turned back into the secret, and needs nothing new configured.
* The web app removes `clientState` from a notification before queuing it, so queued and dead-lettered messages no longer hold it.
* [Message tracing](Message%20Tracing#what-message-tracing-captures-and-what-it-never-does) never captures Microsoft Graph `/subscriptions` traffic, whose responses echo the `clientState`.
* With no client secret configured, the webhook refuses every notification.

**What happens when you upgrade.** Graph can't change an existing subscription's `clientState`, so the importer replaces the subscription, without a gap:

1. On its first cycle on the new build, it creates a new subscription on the webhook URL with `?cs=v1` added, `https://<web app>/api/CallRecordWebhook?cs=v1`:

   ```text
   [Calls Webhook] Replacing call-records subscription id '<old id>' with one for webhook at 'https://<web app>/api/CallRecordWebhook?cs=v1': there is no subscription with the current clientState yet - the existing one predates it, and its clientState is the app's client secret. The new subscription is created first and the old one removed after it.
   [Calls Webhook] Created subscription id '<new id>' for webhook at 'https://<web app>/api/CallRecordWebhook?cs=v1', replacing '<old id>'.
   ```

2. It stops renewing the old subscription, on the bare URL, but leaves it in place for an hour, because during an upgrade the web app can still be the previous version:

   ```text
   [Calls Webhook] Leaving the previous subscription id '<old id>' in place, no longer renewed, for 60 minutes before deleting it: during an upgrade the web app can still be the previous version, which only accepts that subscription's notifications. Both deliver meanwhile, which is harmless.
   ```

3. An hour later it deletes it: `[Calls Webhook] Deleted replaced subscription id '<old id>'.` The hour counts from when the running importer first saw the old subscription replaced, so it starts again if the importer restarts. Whatever happens, the old subscription is no longer renewed, so Graph removes it within two days.

Until then a call can be notified by both subscriptions. That's harmless: a call is saved by its Graph ID, replacing any copy already saved. The upgraded web app still accepts the old subscription's notifications, and says so once per web app process:

```text
[Calls Webhook] Accepted a Teams call notification whose clientState is the legacy value (the app registration's client secret) from subscription '<id>'. It was created before this version derived the clientState from the secret instead; the importer replaces it and deletes it about an hour later, and until then its notifications are still accepted. Logged once per process.
```

The importer records which subscription it created, with a SHA-256 fingerprint of its `clientState` (never the value itself), in the `CallsWebhook` partition of the `AnalyticsState` table. Without a Storage account it can only remember that while it runs, so it replaces the subscription once each time it starts.

**After upgrading, rotate the client secret.** The old secret has been in every call notification and queued message, so treat it as exposed:

1. Create a new client secret on the runtime app registration, put it where the solution keeps it (Key Vault and the `ClientSecret` app setting; see [Security model → Secrets & Key Vault](Security%20Model#secrets--key-vault)), restart the web app and both WebJobs, and once everything works, delete the old secret from the app registration.
2. The importer notices the change on its next cycle and replaces the subscription straight away:

   ```text
   [Calls Webhook] Replacing call-records subscription id '<id>' with one for webhook at 'https://<web app>/api/CallRecordWebhook?cs=v1': it was created with a client secret that has since changed, so the webhook refuses its notifications. The new subscription is created first and the old one removed after it.
   ```

   Between the web app starting with the new secret and that cycle, the webhook refuses the old subscription's notifications (`CallRecordWebhookController invoked. 0 valid changes; <N> invalid changes.`), and those calls aren't imported, so rotate at a quiet time.
3. Remove what may still hold the old secret:
   * **The calls dead-letter queue.** Dead-lettered messages never expire. Replay the calls you still want first (see [Replaying the Teams calls dead-letter queue](Replaying%20the%20Teams%20calls%20dead-letter%20queue)), then delete what's left, with the replay's purge options or with Service Bus Explorer in the Azure portal. The active queue empties itself as the importer processes it.
   * **Message-tracing captures** taken before the upgrade, in the `message-traces` blob container of the solution's storage account, if you ever had [message tracing](Message%20Tracing#message-tracing) on.

**Rotating the secret no longer stops the calls import.** Builds before 1856 renewed the existing subscription, which still carried the old secret, so after a rotation the webhook refused every notification and calls silently stopped arriving. See [Known issues](Known%20Issues#teams-calls-stop-arriving-after-the-client-secret-is-rotated).

**Rolling back** to an older build is safe: it doesn't recognise the `?cs=v1` subscription, so it creates its own on the bare URL, with the client secret as its `clientState` again, and the `?cs=v1` subscription, no longer renewed, expires within two days.

**Certificate-only deployments.** The calls subscription is created with the client secret, so a deployment that authenticates with a [certificate](Certificate%20Authentication) and has no `ClientSecret` has never had a working calls webhook. The importer now says so:

```text
Got exception on ProcessCallQueueAndWebhook: [Calls Webhook] The Teams calls import needs the runtime app registration's client secret (app setting 'ClientSecret'): the Graph subscription is created with it, and the webhook's clientState is derived from it. None is configured (certificate-only authentication), so no subscription is created and the webhook refuses every notification.
```

Configure `ClientSecret` for the calls import, or switch it off (`Calls=False`).

#### No Events Data in Database

Check webjobs are running and any exceptions in Application Insights.

#### "Office365ActivityImporter" Web-Job Restarts

**Older builds** could abort with `FATAL ERROR: No org URLs found in database!`. Current builds continue non-SharePoint workloads when **`dbo.org_urls`** is empty and treat SharePoint/OneDrive audit data as out of scope. With `ActivityLog` (SharePoint audit) switched on, each audit import then logs this warning: `No org URLs found in database. SharePoint/OneDrive audit events will be treated as out of scope; non-SharePoint Activity API workloads can still import.`

For missing SharePoint activity, configure the genuine intended site roots and `exact_match` behavior; do not insert a dummy row merely to get Copilot/Power Platform to run. See [URL scope](Manual%20Install%20Web%20Tracking%20and%20Config#configure-filtered-urls).

### No Logging in Application Insights

If importer telemetry is absent, inspect its WebJob log under `C:\home\data\jobs\continuous` and its configured Application Insights connection. A model/schema mismatch can prevent startup before logging initialises, but absent telemetry alone does not establish that cause. Verify the matching build's schema and the first exception.

## User Data Issues

User import problems, such as leavers who still show as enabled, renamed users, licence discrepancies and the user import checkpoint, are covered on [User Import Troubleshooting](User%20Import%20Troubleshooting).

## A Microsoft Graph page has no value collection

> **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

Microsoft Graph returns lists a page at a time, each page's rows in a `value` collection. Occasionally Graph answers a page with `200 OK` but no `value` (or `"value": null`, or an empty body). Builds before 1856 read that as an empty page and carried on to the next. On a delta query they could then save a checkpoint past rows that were never read, so those changes were lost for good.

From 1856 the importer treats such a page as a **failed page**, exactly like an HTTP error: the read stops there, no checkpoint is saved past it, and the import is retried on the next cycle. You'll see one of these:

| Message | Where |
|---|---|
| `Page <N> of <type> came back without its 'value' collection. Will not retry page & returning results upto the previous page.` | Any import that pages through Graph, when it can keep the pages it read before. |
| `Page <N> of <type> came back without its 'value' collection. Failing the load rather than returning a partial result.` | Imports that must have every page, such as the daily usage reports and the Copilot usage reports. |
| `Graph answered page <N> with no 'value' collection, so the rows on that page are unknown.` | The error carried with the failure, for example `User import - the /users/delta read stopped on page <N> (Graph answered page <N> with no 'value' collection, so the rows on that page are unknown.) after <M> user(s). ...` |
| `Graph returned sent-items page <N> without its "value" collection.` | The sent-email import, for one mailbox. |
| `Graph returned page <N> without its 'value' collection.` | The Copilot interaction-history import, for one person. Their progress isn't moved forward. |
| `SharePoint Site Usage: page <N> of the report came back from Graph without its "value" collection. Nothing from this report was saved; it is retried on a later cycle.` | The weekly SharePoint site usage report. |

**What to do.** Nothing, if it happens now and again: it is a transient Graph fault, and the next cycle reads the page again. If the same import reports it on every cycle, [open a GitHub issue](https://github.com/pnp/Microsoft365-Analytics-Insights/issues) with the message, after removing any user names.

## Usage report and sent-email issues

> **Since Stable 1856.** Everything in this section comes from [PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768), which shipped in [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856).

### Usage reports are refused because identities are concealed

**Symptom.** Microsoft 365 usage-report data (Teams, Outlook, OneDrive, SharePoint, Viva Engage, Microsoft 365 apps) stops arriving, and each daily run logs an error for every report, for example:

```text
Teams user activity: IMPORTANT: usage reports have associated user email concealed - every one of the 1,234 row(s) TeamsUserUsageLoader returned from Graph had a concealed (hashed) identity, because the tenant has 'Display concealed user, group, and site names in all reports' turned on. Nothing was saved for this report: the rows cannot be linked to real users, and importing them would create one placeholder record per row. To import this data, turn that setting off in the Microsoft 365 admin centre (Settings > Org settings > Services > Reports). See the Office 365 Advanced Analytics Engine prerequisites. The other activity reports are unaffected. Retrying sooner cannot help, so this report is tried again with the next once-a-day run of this phase.
```

followed by a summary that starts `Activity reports did NOT fully import` and names each report as `(identities concealed)`.

**Cause.** The tenant's Microsoft 365 reports setting **Display concealed user, group, and site names in all reports** is on. It is on by default for new tenants. Microsoft Graph then still answers normally, but replaces every user name (and Viva Engage group name) with a hash. Builds before 1856 imported those hashes as if they were people, creating one placeholder user per licensed account, with activity that could never be linked to the real person. That's the "two users for the same activity" effect described in [Prerequisites](Prerequisites#tenant--subscription-configuration).

**What the importer does from 1856.** When every identity in a report is concealed, it saves nothing for that report and logs the error above. It stops downloading the report's other dates as soon as one whole date comes back concealed (`<report>: every identity Graph returned for <date> is concealed (hashed), so the report cannot be imported; not downloading its remaining dates.`). When only some rows are concealed, it skips those and saves the rest: `<report>: skipping <N> of <M> row(s) whose identity Graph returned concealed (hashed); they cannot be linked to a real user or group. The other rows are saved normally.` The other reports are unaffected, and the once-a-day schedule still applies, so a refused report is tried again with the next daily run rather than on every cycle.

**What to do.** In the [Microsoft 365 admin center](https://admin.microsoft.com), go to **Settings → Org settings → Services → Reports** and clear **Display concealed user, group, and site names in all reports**. See [Microsoft's guidance](https://learn.microsoft.com/en-us/office365/troubleshoot/miscellaneous/reports-show-anonymous-user-name). The importer picks the data up at its next daily run. To try sooner, delete the `ImportSchedule` row `UserActivityLastImported` (see [Runtime state reference → Forcing a re-import](Runtime%20State%20Reference#forcing-a-re-import-clearing-the-last-run-flags)).

### Placeholder users from concealed usage reports are deleted after upgrading

> **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

**Affects:** tenants where the reports setting **Display concealed user, group, and site names in all reports** was on while a build before 1856 imported usage reports.

**Background.** Builds before 1856 imported each concealed (hashed) identity in a usage report as if it were a person. They created a `dbo.users` row named after the hash, and stored that identity's usage-report rows against it. That's the "two users for the same activity" effect described in [Prerequisites](Prerequisites#tenant--subscription-configuration). Stable 1856 no longer creates these rows ([above](#usage-reports-are-refused-because-identities-are-concealed)). Its activity importer also deletes the ones already in the database, together with their usage-report rows.

**What is deleted.** A user is deleted only if all of these are true. They are checked again on the row itself just before it's deleted:

* its `user_name` is exactly 32 characters, each `0`–`9` or a lower-case `a`–`f` (for example `0123456789abcdef0123456789abcdef`). That's how builds before 1856 stored a hash; a real sign-in name always has an `@`;
* its `azure_ad_id` and `mail` are empty, so the user import has never matched it to a Microsoft Entra account;
* nothing refers to it except the per-user usage-report tables: `teams_user_activity_log`, `teams_user_device_usage_log`, `outlook_user_activity_log`, `onedrive_usage_activity_log`, `onedrive_user_activity_log`, `sharepoint_user_activity_log`, `yammer_user_activity_log`, `yammer_device_activity_log` and `platform_user_activity_log`.

Its rows in those tables are deleted with it.

**What is kept.** Any such user that other data refers to is kept: for example an audit event, a Copilot interaction or Copilot usage-report row, a licence, a Teams record, an organisation value, or being someone's manager. Every foreign key to `dbo.users` counts; the importer reads them from the database on each run. So do the user columns that have no foreign key, in `audit_events`, `copilot_chats`, `user_license_history` and `user_org_import_changes`. A kept user keeps its usage-report rows too. A name of any other length, or one with an upper-case letter, an `@` or any other character, is never touched.

**What you'll notice**

* **A one-off drop in the number of users** in `dbo.users`, and in any figure that counts users with usage-report activity.
* **Past usage-report totals fall for the days when names were concealed.** The Teams, Outlook, OneDrive, SharePoint, Viva Engage and Microsoft 365 apps activity stored against the placeholders is deleted with them. Those rows could never be linked to a person, so the figures for named people don't change, but totals that included them fall.
* **To keep those rows, turn the cleanup off before you upgrade**, as described under *Turning it off* below. Once deleted, they can only be brought back from a backup.

To see roughly how many placeholders a database has before you upgrade, run this read-only query. It gives an upper bound, because some of them will be kept:

```sql
SELECT COUNT_BIG(*) AS placeholder_users
FROM dbo.users AS u
WHERE DATALENGTH(u.user_name) = 32
  AND u.user_name COLLATE Latin1_General_BIN2 NOT LIKE '%[^0-9a-f]%'
  AND (u.azure_ad_id IS NULL OR DATALENGTH(u.azure_ad_id) = 0)
  AND (u.mail IS NULL OR DATALENGTH(u.mail) = 0);
```

**How it runs**

* Automatically, in each cycle of the activity importer (the `Office365ActivityImporter` WebJob): after that cycle's user, audit and other imports, and before the once-a-day usage-report import starts. It runs whether or not the usage-report import is turned on, so a tenant that has since turned that import off is cleaned up too.
* In batches. Each batch is one transaction, so it deletes all of its users and their usage-report rows, or nothing. Batches are auto-sized: the sizing aims for about 10 seconds a batch, plans against a 30-second limit, and has a 90-second command timeout. Neither figure is a guarantee: an occasional slow batch can take longer. A batch that reaches 90 seconds is cancelled and rolled back. Each run has a **2-minute budget**: no new batch starts after 2 minutes, but a batch that is already running is allowed to finish, and the first batch always runs. The checks before the first batch, which find the placeholders and the data that refers to them, have a separate **10-minute budget**: if they run out of it, the run stops before any batch, changes nothing, and tries again an hour later. So a run can take longer than 2 minutes, and a large backlog is spread over several cycles. Each run starts again from the rules above, so an interrupted run simply carries on next time.
* It takes the users-and-licences lock without waiting for it. If another writer holds the lock (the user import, perhaps on another instance, or a one-person refresh), it skips that cycle. It also waits while the once-a-day usage-report import runs in the background, because that import is the only other writer of the rows it deletes.
* When nothing is left to delete, it looks again once every 24 hours. After a failed batch, it tries again an hour later, with smaller batches for a while. A batch that times out halves the largest batch the cleanup will plan, and so does a step up to a much larger batch that overruns the 30-second limit. That limit doubles back once every 24 hours without another size-related failure. Batches that keep overrunning at a size that used to fit can set the limit too.

**How long it takes.** As an illustration, not a promise, here is one synthetic test of the cleanup in Stable 1856: a directory of 200,000 users with 5,000 placeholders, each with 30 days of rows in all nine tables. The cleanup deleted all 5,000 placeholders in 33.9 seconds, in 8 batches: about 148 users a second. The batches took between 1 and 6.4 seconds each (median 5.7), and their size settled at 1,000 users. Your rate depends on how many rows each placeholder has, and on the database's disk and transaction-log capacity. A busy or small database can be much slower. Whatever the rate, a large backlog is cleared a slice at a time, over as many cycles as it needs.

**Turning it off.** On the App Service, under **Configuration → Application settings**, add **`CleanUpConcealedIdentityUsers`** with the value `false` before the new build's WebJobs start. See [Importer tuning reference → Tuning & advanced](Importer%20Tuning%20Reference#tuning--advanced). `false` turns it off, and `true`, or a missing or empty setting, leaves it on; letter case doesn't matter. Any other value, such as `0`, `no`, `off` or a typo, isn't understood: because the delete can't be undone, the cleanup then **fails closed** and stays off, and the importer logs an error about it (below). So set exactly `true` or `false`. It's a runtime setting, not part of the installer's saved configuration. The installer keeps it when you upgrade, because the installer keeps app settings it doesn't manage. The importer reads it when it starts, so if you change it while the importer is running, restart the WebJob. Turning the cleanup off stops further deletions; it doesn't bring back what was already deleted. Once the importer has started, it logs one of these the first time it reaches the cleanup:

```text
Concealed-identity user cleanup is turned off by the CleanUpConcealedIdentityUsers=false app setting: placeholder users that older versions created from concealed usage-report identities are left in the database.
```

```text
Concealed-identity user cleanup is turned OFF: the CleanUpConcealedIdentityUsers app setting is '<value>', which is neither true nor false, so it is ignored and the irreversible delete fails closed. Set it to true to run the cleanup, or to false to switch it off for good (and silence this message).
```

The second is an error, logged once each time the importer starts, when the value isn't `true` or `false`.

**Messages.** Each run writes at most one line to the activity importer's log (see [Getting Problem Logs](#getting-problem-logs)). Numbers are shown as `<N>`.

| Message | What it means | What to do |
|---|---|---|
| `Concealed-identity user cleanup: deleted <N> placeholder user(s) that an older version created from concealed (hashed) usage-report identities, with their <N> usage-report row(s) (<table> <N>, ...), in <N> batch(es) taking <N> s.` | A run deleted these users and rows. The line goes on to say what is left, either `<N> still to check, in the next cycle(s).` or `None left to check; the next cycle confirms it.` It ends with the totals since the importer started: `Deleted since the importer started: <N> user(s), <N> usage-report row(s). Set the CleanUpConcealedIdentityUsers app setting to false to turn this off.` | Nothing. |
| `<N> user(s) that look like concealed identities were kept, because other data (audit, Copilot, licence, Teams or similar) refers to them or the user import has matched them.` (part of a run's line) | Those users stay, with their usage-report rows. | Nothing. |
| `Concealed-identity user cleanup: nothing deleted in <N> batch(es).` followed by `None left to delete; checked again in 24 hours.` | Every user that looks like a placeholder is one that is kept. | Nothing. |
| `Concealed-identity user cleanup: no placeholder users from concealed usage-report identities in the database. Checked again every 24 hours.` | There is nothing to do. This is logged once after the importer starts. | Nothing. |
| `Concealed-identity user cleanup is waiting for the usage-report import running in the background to finish; it carries on in a later cycle.` | The once-a-day usage-report import is running. | Nothing. |
| `Concealed-identity user cleanup skipped this cycle: another writer of users and licences (the user import, possibly on another instance, or a one-person refresh) holds the users-and-licences lock. It tries again next cycle.` | Another writer holds the lock, as the message says. | Nothing, unless it appears on every cycle. If it does, check that only one activity importer is running against the database. |
| `Concealed-identity user cleanup: could not run - failed at step '<step>' (<error type>, SQL error <N>): <message> Nothing was changed; it tries again in 60 minutes.` (an error; `SQL error <N>` only for a SQL error) | It failed before deleting anything, for example because the database couldn't be reached. | Fix what the message reports. The cleanup retries by itself. |
| A run's line containing `Stopped before any batch: reading the tables that refer to users ran out of its time budget after <N> minutes, so nothing was changed; the cleanup tries again in 60 minutes.` (a warning) | The checks before the first batch took longer than their 10-minute budget, so nothing was deleted. | Nothing, unless it keeps happening. If it does, check the database's load and size, or turn the cleanup off. |
| A run's line containing `Stopped by an error at step '<step>' (<error type>, SQL error <N>): <message> That batch (<N> users, <N> s) was rolled back as a whole; the cleanup tries again in 60 minutes.` (an error) | A batch failed and was rolled back, so none of its users or rows were deleted. It may have timed out, waited too long for a lock, or hit a deadlock. Whatever earlier batches deleted stays deleted. The cleanup tries again an hour later, with smaller batches for a while. | Nothing, unless it keeps happening. If it does, look for long-running work that blocks `dbo.users` or the usage-report tables, and check the database's disk and log capacity. |
| A run's line containing `Stopped: the users-and-licences lock was lost part-way (its database connection dropped).` (a warning) | The connection holding the lock dropped, so the run stopped before its next batch. | Nothing. It carries on next cycle. |
| `Concealed-identity user cleanup is turned OFF: the CleanUpConcealedIdentityUsers app setting is '<value>', which is neither true nor false, so it is ignored and the irreversible delete fails closed. ...` (an error, once after each start) | The setting has a value other than `true` or `false`, so the cleanup is off. | Set it to `true` or `false`, then restart the WebJob. |

### SharePoint site usage (weekly report) isn't updating

The SharePoint site usage report is weekly: the importer stores the report Microsoft Graph refreshes on **Sunday**. Graph offers only its newest refresh, so a Sunday that isn't downloaded while it is the newest is lost for good. Builds before 1856 retried the weekly report on the daily reports' once-a-day schedule, which drifts later each day and could step over that window.

From 1856 the weekly report has a schedule of its own, checked on every cycle:

* **Sunday's report isn't published yet.** It waits until it can be, then tries every hour until it is stored, and says so: `SharePoint sites weekly usage: Graph returned <N> row(s), <M> with a usable site URL, but none of those had a Sunday refresh date (newest refresh date: <date>). Not recording a data-success stamp; retrying at <time> UTC, then every 60 minutes until Sunday's report is stored - on its own schedule, not the daily reports' once-a-day one.`
* **Site names are concealed.** With the setting described above turned on, Graph returns sites with no URL and an all-zero site ID, so they can't be identified. The importer logs `IMPORTANT: SharePoint Site Usage: <N> of the <N> row(s) Graph returned have no site URL and a blank or all-zero site id, which is how Graph reports sites while the tenant has 'Display concealed user, group, and site names in all reports' turned on. Those sites cannot be identified, so their rows were skipped without being looked up. ...`. It no longer downloads the whole report every hour for nothing. While Sunday's report is still the newest Graph offers, it tries again every 4 hours, so that turning the setting off in time still saves that week; otherwise it waits at least a day, and until the next Sunday's report can have been published.
* **A download fails.** It is retried in 60 minutes, whether or not the daily reports are due. A page Graph returns in a form that can't be read, or without its `value` collection, now fails that download (`SharePoint Site Usage: Graph returned page <N> of the report in a form that could not be read. Nothing from this report was saved; it is retried on a later cycle.`). Builds before 1856 requested an unreadable page again and again, indefinitely, which could hang the import cycle.

The weekly report's next attempt is kept in the `ImportSchedule` partition of `AnalyticsState`, row `UserActivityReportNextAttemptUtc:SharePointSitesWeeklyUsageReportLoader`. Deleting that row lets it try again on the next cycle, unless it stored a report in the last 24 hours.

### Other usage-report messages

* `<report>: Graph returned <N> extra row(s) for a user or group it had already reported for <date>. Kept the last row for each; the report is otherwise unaffected.` Information only. Graph sometimes sends two rows for the same person on one date: OneDrive, for example, identifies an owner by sign-in name alone, so a re-hired owner can appear twice. Builds before 1856 failed the whole report on every cycle when that happened.
* `Reading all activity reports from 25 days back (the UsageReportsDaysBack setting; the audit import's DaysBeforeNowToDownload window is separate)...` The daily usage reports now have their own look-back, `UsageReportsDaysBack`. See [Importer tuning reference → Tuning & advanced](Importer%20Tuning%20Reference#tuning--advanced).

### Sent emails: a mailbox is read again from the start, or its first read takes several cycles

**A rejected checkpoint now recovers.** The sent-email import keeps a Microsoft Graph delta token per mailbox. When Graph refuses one as expired or reset, the importer (from 1856) discards it and reads that mailbox's Sent Items again from the start:

```text
Sent emails: Microsoft Graph rejected the stored sync checkpoint for 'user@contoso.com' (...): it has expired, or Graph has reset synchronisation. Discarding it and reading this mailbox's sent items again from the start; messages already imported are recognised by their Graph message id and skipped.
```

Builds before 1856 kept the refused token, so that mailbox stopped importing for good; a `syncStateNotFound` refusal was even taken to mean the person had no mailbox, and they were skipped. Only a refusal of the stored checkpoint itself (HTTP `410`, `syncStateNotFound` or `Request_UnsupportedQuery`, or for a saved continuation link any `400` or `410`) discards it. Throttling, `401`/`403`, server errors and timeouts keep it.

**Reads are bounded.** One mailbox read returns at most **1,000 messages per import cycle**, or **200** when message bodies are read for sentiment scoring. So the first read of a large Sent Items folder, or a read from the start after a rejected checkpoint, is spread over several cycles. Each cycle saves its messages first, then records where it stopped, under `SentEmailsNextPage-<UPN>` in the `SentEmails` partition of `AnalyticsState`, and the next cycle carries on from there. The mailbox's delta token is only saved once the messages it covers are in SQL. Ordinary incremental reads fit in one cycle and are unaffected.

## Web traffic import issues (Application Insights)

> **Since Stable 1856.** Everything in this section comes from [PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768), which shipped in [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856).

These concern the **AppInsightsImporter** web job, which copies SharePoint web-tracking data (page views, clicks, searches) from Application Insights into SQL.

### A day of web traffic failed to save

**How the import keeps its place.** From Stable 1856 the importer reads what Application Insights has *ingested* since its last cycle, whatever day the page views are dated, and keeps its place in an ingestion-time cursor, in the `AppInsightsImport` partition of the `AnalyticsState` table (see [Runtime state reference](Runtime%20State%20Reference#runtime-state-in-azure-table-storage)). The cursor moves only when a cycle gets to the end. Until there is a cursor, for example on the first run, it reads whole days from the newest page view it has stored. Builds before 1856 always carried on from the newest stored page view. One that failed to save a day logged `Failed saving data for day <date>: ... Skipping this day and continuing.` and moved on, so the failed day was never read again: even a brief SQL error left a permanent gap.

**A failed day stops the cycle.** When a day fails to download or to save, the importer stops there, and the next cycle retries it before any later day:

```text
Failed saving data for day 2026-10-20 (attempt 1 of 3). Stopping this run here; the day will be retried next cycle, before any later day. AppInsightsDay: Day=2026-10-20; Outcome=Failed; Stage=<stage>; Attempt=1/3; ...
```

It says `Failed downloading data` when the download failed. The line ends with the chain of errors, and the exception itself is in the `exceptions` table. A cycle that stops early records neither `FinishedSectionImport` for the hits import nor `FinishedImportCycle`. Before there is a cursor, a cycle whose starting point has moved past the failed day says it is going back for it: `Day 2026-10-20 failed in an earlier cycle; starting from it so it is retried before any later day.`

**After 3 failures in a row** the importer stops forcing retries of that day, so one bad day can't hold up the import indefinitely, and carries on with later days:

```text
Failed saving data for day 2026-10-20 again (3 failed attempts in a row). Stopped forced retries of this day and continuing with later days. What this cycle read for the day and did not save may not be read again automatically; ReadHitsDaysBeforeToday re-reads it. AppInsightsDay: Day=2026-10-20; Outcome=RetriesStopped; ...
```

It also sends one `AppInsightsDayGivenUp` custom event for that day. The attempt count is kept in memory, so restarting the web job starts it again from zero. This doesn't have to leave a gap: rows for that day that Application Insights ingests later are still read. But what the failed cycles read and didn't save isn't read again by itself. To find days given up on:

```kql
customEvents
| where name == "AppInsightsDayGivenUp"
| project timestamp, Day = tostring(customDimensions.Day), FailedStage = tostring(customDimensions.FailedStage),
          Attempts = todouble(customMeasurements.Attempts)
| order by timestamp desc
```

**To recover a day the importer gave up on:**

1. Fix the cause shown in the error.
2. On the App Service, set the application setting `ReadHitsDaysBeforeToday` to the number of days back to that day, for example `5` for a day five days ago. Changing the setting restarts the web jobs. While it's set, every cycle re-reads whole days from that many days ago and leaves the cursor where it is. Days that were already saved aren't duplicated.
3. Wait for a cycle to finish: an `AppInsightsImportCycle` custom event with `Outcome` `Succeeded` and `Mode` `Backfill`.
4. Remove the setting, so that later cycles go back to reading from the cursor.

Only data that Application Insights still holds can be re-read, so a day older than its retention period can't be recovered.

### Application Insights returned partial results

An Application Insights query returns at most **500,000 rows, or about 100 MB**, and marks anything bigger as partial. When a busy day went over that, builds before 1856 stopped the import (`Application Insights returned an error or partial query results. The import is halted to avoid losing data; automatic query-window splitting is not implemented.`).

From 1856 the importer asks only for the columns and the event types it imports, and plans its queries from an hourly count of what there is to read, in windows meant to hold at most 20,000 rows each. When a window still comes back partial, it splits that window in half, and halves again, until every piece comes back complete:

```text
Application Insights returned partial <type> results for <window> (the query reached its row or size limit). Querying each half of that window instead.
Read the <type>s for <window> in <N> pieces, as the window is over the Application Insights query limits.
```

`<window>` reads like `2026-10-20 09:00:00 to 2026-10-20 10:00:00 UTC`, followed by the ingestion times it covers when the importer is reading from its cursor. Windows are never smaller than one minute: if even the smallest window comes back partial, the day's import stops with `Application Insights returned partial <type> results even for the <N>-second window from <time> UTC, the smallest it is split into. The import is halted to avoid losing data.`, rather than save part of it.

### Clicks, or a second person's page views, are missing

* **Clicks.** Builds before 1856 imported a click only if it was newer than the newest click already stored for the whole tenant. Click times come from each browser's clock, so a click that reached Application Insights late was dropped for good, and one browser with its clock set ahead stopped every click in the tenant being imported until real time caught up. From 1856 the importer recognises a click it already has by its page view, link URL and time, so late clicks are imported and nothing is imported twice.
* **Shared browser sessions.** The tracker's session ID is a browser session cookie, so everyone using the same browser profile (a shared device, or someone switching accounts) shares it. Builds before 1856 created a session only for a session ID they had never seen, so once one person's session was stored, the page views and searches of anyone else in that browser session were silently dropped. From 1856 the importer keeps one session per session ID and person.

Both apply to what the importer reads from now on; days it has already finished with aren't read again.

### The web job keeps running after a failed cycle

Builds before 1856 let an error escape a cycle, for example a SQL error loading the URL filters, end the **AppInsightsImporter** process, so the web job restarted. From 1856 the importer logs `Import cycle failed: <error>. Trying again after the normal pause.` and carries on. That cycle doesn't record `FinishedImportCycle`.

## Web portal messages

> **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)).

| Where | What you see | What it means | What to do |
|---|---|---|---|
| **Insights → Overview** | A tile shows `-` instead of a number | That figure couldn't be counted just now. Most counts now come from SQL's own row-count metadata, the same source as **Service health → Data overview**, and the whole set gives up after 30 seconds rather than holding up the page. | Reload a minute later. If it persists, check **Service health** and look in the web app's Application Insights for traces starting `Home page figure`. |
| **Administration → Teams permissions** | *Couldn't reach Microsoft Entra ID to refresh your Teams connection. Try again in a few minutes.* and a **Try again** button | The web app couldn't refresh your connection because Entra ID was unreachable, timed out, throttled the request or failed. Connecting again wouldn't help, because it ends at the same Entra ID endpoint. | Wait, then select **Try again**. If it persists, check the web app's outbound access to Microsoft Entra ID. |
| **Administration → User scope**, starting a purge | *More people are outside the scope now than the number you confirmed, so the purge did not start and nothing was removed. Check the new number, then tick the box again to confirm it.* | The number outside the scope grew between showing it to you and starting the purge (HTTP `409`). | Check the new number on the page, then confirm again. See [Purging people outside the scope](User%20Scope%20and%20Purge#purging-people-outside-the-scope). |
| **Administration → User scope**, starting a purge | *UserGroupsFilter has changed since this page was loaded, so the purge did not start and nothing was removed. Check the filter and the new numbers, then confirm again.* | The filter changed after the page loaded (HTTP `409`). | Check the filter and the new numbers, then confirm again. |
| **Administration → Prompt categories**, saving or resetting | *The prompt categorisation settings were changed after this page loaded them, so nothing was saved. Reload to see the current settings, then make your changes again.* and a **Reload** button | Another administrator saved or reset the settings in the meantime (HTTP `409`). | Select **Reload**, then make your changes again. |
| **Administration → Service health** | *Couldn't load import liveness: Timed out after 40 seconds.* (or *exceptions*, or *component health*) | Application Insights or Service Bus didn't answer within 40 seconds. The section is shown as unavailable instead of holding up the page; it's tried again 20 seconds later. Component health that timed out counts as a failed check, never as *all checks passing*. | Reload after a short wait. If it persists, check Application Insights and Service Bus. |
| **Administration → User import** | *Couldn't load the user import checkpoint (503).* or *Couldn't clear the user import checkpoint (503).* | If the web app's log says `User import checkpoint - couldn't read the configured user organisation types (...), so the checkpoint key cannot be worked out`, the database couldn't be read, so the page couldn't tell which row holds the checkpoint. **Nothing was cleared.** Builds before 1856 cleared a row they could work out and reported success, while the real checkpoint survived. | Try again once the database answers. |
| **Insights → Teams Explorer**, exporting | *Couldn't export dormant (503).* (or *people*, *teams*, *channels*, *adoption*) | The query behind the file failed. Builds before 1856 downloaded a file with only its header row, which read as "nobody is dormant". | Try again later. If it persists, check the database's load. |
| Any page, from a browser other than one on the web server itself | A generic error page with no exception details | The website's release configuration now sets `customErrors mode="RemoteOnly"`, and its API returns no exception details to remote callers. Builds before 1856 sent the exception type, message and stack trace to any caller, including anonymous ones. | Look the error up in the web app's Application Insights (the `exceptions` table), where it is still recorded. |

## Enabling/Disabling Imports

Which imports run is set by the `ImportJobSettings` app setting: a `;`-separated list of flags, such as `GraphUsersMetadata=True;Copilot=True;GraphUsageReports=True`. A flag that's missing, or set to `False`, is off. There are 16 flags: `ActivityLog`, `Copilot`, `ImportPowerPlatform`, `ImportDlp`, `WebTraffic`, `GraphUsersMetadata`, `GraphUsageReports`, `GraphTeams`, `GraphCopilotUsageReports`, `CopilotInteractionHistory`, `Calls`, `SentEmails`, `CopilotStudioCredits`, `AzureCostManagement`, `Agent365PackageCatalog` and `CopilotCostManagement`. See [Configuration reference → What to import](Configuration%20Reference#what-to-import--importjobsettings) for what each one does and what it needs.

**Change them in the installer.** Choose the imports in the [Installer Configuration Workspace](Installer%20Configuration%20Workspace) and run the installer. It writes `ImportJobSettings`, together with the two settings that depend on it:

* `ContentTypesListAsString`: the Office 365 Management Activity API feeds the importer subscribes to. `ActivityLog` needs `Audit.SharePoint`; `Copilot` and `ImportPowerPlatform` need `Audit.General`; `ImportDlp` needs `DLP.All`. The importer subscribes only to the feeds this setting lists, and doesn't check it against the flags.
* `CopilotCostConnectionEnabled`: `true` when `CopilotCostManagement` is on, so the web app and the importer agree whether the Copilot credit history preview is on.

**Change them by hand in App Service** only for a temporary change, such as pausing one import during an incident:

1. Open **App Service → Settings → Environment variables → ImportJobSettings**. Change only the flag you need, and keep the rest of the semicolon-separated value. Applying the setting restarts the app; see [App Service settings](https://learn.microsoft.com/en-us/azure/app-service/configure-common).
2. If you switch on `ActivityLog`, `Copilot`, `ImportPowerPlatform` or `ImportDlp`, also add its feed, as listed above, to `ContentTypesListAsString`, separated by `;`. Otherwise that feed isn't subscribed and its data doesn't arrive, and nothing reports an error. If you switch on `CopilotCostManagement`, also set `CopilotCostConnectionEnabled` to `true`.
3. Make the same change in the installer's configuration before the installer next runs. Every installer run, including every upgrade, writes these three settings again from its saved configuration, and so undoes a change made only in App Service.

The next import cycle skips whatever isn’t enabled.

## Network Restrictions for App Service HTTPS Deployment and SQL

Some customers have firewall restrictions that limit outbound traffic. The installer needs:

- TCP 1433 to the configured SQL Server.
- HTTPS/443 to the App Service SCM endpoint: `https://<app-name>.scm.azurewebsites.net`.

The **Test configuration** function validates SQL connectivity and can auto-detect an existing SQL target. App Service content is deployed through Kudu ZIP deployment over HTTPS, so FTP control/data ports and passive-mode firewall rules are not required.

If deployment cannot reach the SCM endpoint, the install log reports an App Service HTTPS deployment error. Check DNS resolution, outbound HTTPS policy, proxy configuration, App Service public/private access, and SCM access restrictions.

For private-only deployments, run the installer from a machine connected to the configured VNet and able to resolve the private SCM endpoint.

## Power BI Refresh Troubleshooting

If a Power BI report refresh reports a missing SQL object, open its data-source/Power Query settings and confirm that the expected reporting views exist in the selected database. Check the installed schema and SQL extensions before remapping a view. Do not recreate views from an unrelated build. See [Power BI refresh troubleshooting](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-troubleshooting-refresh-scenarios).

Why this happens isn’t clear, but when creating a Power BI report from a template, references to some SQL views can get lost.

To fix this click the "transform data" button in Power BI desktop:


Once there, find any table that’s showing a yellow exclamation point. Click "edit settings" which will open a browser to the SQL objects in the database (tables & views).


Select the view that’s got the same name and click "OK". You’ll have to close & apply the changes but hopefully the data refresh will now work.

## SharePoint Install Sign-in Errors

The installer signs you in to SharePoint by opening your **default web browser**. This only happens when **Web sessions** is ticked under **Workloads** — with web tracking off, the SharePoint site list is used purely as a URL filter for the audit-log import and no sign-in is requested.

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
