[Troubleshooting](Troubleshooting) → **Teams and Calls Troubleshooting**

This page is for administrators whose Teams or Teams calls data is missing, stale or failing to import. For each problem it says what to check, quotes the log lines the importer writes so you can search for them in Application Insights, and says what to do. It describes Stable 1856 and later. On an older build, check [Known issues → Fixed issues](Known%20Issues#fixed-issues-upgrade-to-resolve) first: upgrading may be the fix.

The **Office365ActivityImporter** WebJob imports both kinds of data:

* **Teams**, in the Graph import of each import cycle, when it's due: teams, channels, owners, members and tabs, plus deep analytics of channel messages (keywords, sentiment and languages) for the Teams an administrator has authorised. The Teams **usage reports** (`teams_user_activity_log`, `teams_user_device_usage_log`) come from a different import: see [Usage Reports and Email Troubleshooting](Usage%20Reports%20and%20Email%20Troubleshooting).
* **Teams calls**, all the time, separately from the cycle. Microsoft Graph notifies the web app's webhook of each call, the webhook puts the notification on a Service Bus queue, and the WebJob reads the queue and saves the call record to SQL.

On this page:

* [No new Teams, channels or membership data](#no-new-teams-channels-or-membership-data)
* [Teams deep analytics: when a Team's authorisation is kept or removed](#teams-deep-analytics-when-a-teams-authorisation-is-kept-or-removed)
* [No calls data in database](#no-calls-data-in-database)
* [Calls that fail to import: retries, pauses and dead-letters](#calls-that-fail-to-import-retries-pauses-and-dead-letters)
* [How the calls webhook authenticates notifications](#how-the-calls-webhook-authenticates-notifications), including [rotating the client secret](#rotating-the-client-secret), what to do [after upgrading from a build before 1856](#after-upgrading-from-a-build-before-1856), and [certificate-only deployments](#certificate-only-deployments)

To put dead-lettered calls back on the queue, see [Replaying the Teams calls dead-letter queue](Replaying%20the%20Teams%20calls%20dead-letter%20queue). **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #870](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/870)), an administrator can also reprocess or clear them in the web portal, under **Administration → Service configuration** ([details](Replaying%20the%20Teams%20calls%20dead-letter%20queue#reprocessing-or-clearing-from-the-portal)).

## No new Teams, channels or membership data

<a id="no-teams-channels-or-membership-data-fixed-in-stable-1856"></a><a id="no-teams-channels-or-membership-data-fixed-in-the-next-release"></a>

**Symptoms.** The Teams crawl writes nothing new: no new rows in `team_membership_log`, `team_owners` or `teams_channel_tabs_log`, and no new deep-analytics channel statistics for authorised Teams. The Teams usage reports can still arrive, because they come from the Microsoft 365 usage reports, not from the crawl.

**Check these, in order:**

1. **Your build.** Stable builds 1626 to 1854 crawl no Teams at all, and report success with no error. Upgrading fixes it: see [Known issues → Teams data stopped importing from Stable build 1626](Known%20Issues#teams-data-stopped-importing-from-stable-build-1626).
2. **That the Teams import is on and finishing.** `GraphTeams` must be on in `ImportJobSettings` (see [Enabling/disabling imports](Troubleshooting#enablingdisabling-imports)), and each crawl that finishes sends a `FinishedSectionImport` event for **Teams import** (see [Check that every import is finishing](Troubleshooting#check-that-every-import-is-finishing)).
3. **The warnings below.**

**No group reported its workloads.** Microsoft Graph returns, for each Microsoft 365 group, the workloads provisioned on it (`resourceProvisioningOptions`, which contains `Team` for a group with a Team). If Graph returns groups but none of them reports its workloads, the importer can't tell which groups are Teams. It imports none, doesn't count the Teams import as run, so it is tried again on the next cycle, and logs this warning:

  ```text
  Teams import: Graph returned <N> group(s) but none of them reported its provisioned workloads ('resourceProvisioningOptions'), so no Team could be identified and none will be imported this cycle. Unless the tenant genuinely has no Microsoft 365 groups, this is an importer fault, not a tenant without Teams.
  ```

Unless the tenant genuinely has no Microsoft 365 groups, this is an importer fault: [open a GitHub issue](https://github.com/pnp/Microsoft365-Analytics-Insights/issues). The installer's **Test configuration** checks the same thing: it reads one Team's channels, and reports `Successfully verified Graph API for Teams: found a Team and read its channels.` only when it could.

**The first crawl after upgrading from builds 1626 to 1854** reads **every** Team in the tenant again, so on a tenant with many Teams it takes far longer, and makes far more Microsoft Graph calls, than usual. It logs `Teams import: resolving members against <N> known user(s).` and then `Loading & saving to SQL <N> groups/teams over <N> threads...`, where `<N> groups/teams` is how many Teams it found. Each crawl records a snapshot for the day it runs, so the days those builds missed stay empty. Nothing can recreate them.

### One Team that fails doesn't stop the crawl

A Team that can't be loaded or saved, or an owner, member or reactor that Microsoft Entra ID can't find (a deleted account, or an app that owns the group), is logged and skipped, and the other Teams carry on. Look for these lines:

| Log line | What it means | What to do |
|---|---|---|
| `Team '<name>': <N> member(s) weren't found in Entra ID (deleted, or not a user account), so their membership isn't recorded.` | Information only. A reaction by someone Entra ID can't find is still counted, against *Unknown User*. | Nothing. |
| `Teams import: <N> of <M> Team(s) couldn't be loaded or saved this cycle and will be tried again next cycle (most common: <failure>); the error for each is logged above. The other Teams were imported.` | Some Teams failed. Each failure is logged just before this line, starting `Couldn't load team from Group` or `Couldn't save Group`. | Read the error for each Team. Those Teams are retried at the next Teams crawl. |
| `Teams import: all <N> Team(s) failed to load or save this cycle - most likely an outage rather than a problem with any one Team (the error for each is logged above; most common: <failure>). The Teams import is not counted as run, so it is tried again later, after a back-off that grows from one hour up to the normal interval.` | Every Team failed, which usually means Microsoft Graph or SQL was unavailable. | Check the errors logged before it. Nothing to do if they were transient: the Teams import is retried after a back-off, starting at one hour. |

## Teams deep analytics: when a Team's authorisation is kept or removed

Each Team authorised on **Administration → Teams permissions** has a stored delegated refresh token (see [Portal permissions → Teams deep analytics](Portal%20Permission%20Verification#teams-deep-analytics-delegated-graph-permissions)). The importer deletes that token **only** when there's evidence that the token itself is no good. An outage, throttling, a sign-in policy or the importer's own rejected credential leaves it in place, so it works again once the problem is fixed. When the token is deleted, an administrator has to authorise the Team again.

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

Three more things to know:

* **Long channel reads carry on.** A delegated access token lasts about an hour, and reading one very busy channel can take longer. The importer renews the access token five minutes before it expires (`Renewed the Team's access token before it expired; the channel read carries on.`). An access token refused part-way through is replaced, and counts against the Team's authorisation only if its replacement is also refused within five minutes of being minted.
* **Authorisations don't lapse after about 90 days.** Each time Entra ID issues a new refresh token, it is stored: `Stored the renewed refresh token for Team '<name>'.`
* **Authorising a Team again during a crawl is safe.** A token is deleted only if it is still the one the crawl read. If an administrator authorised the Team again in the meantime, the new authorisation is kept: `Kept the refresh token stored for Team '<name>': the Team was authorised again while this crawl ran, and only the token the crawl read was refused. The new authorisation is used next cycle.`

## No calls data in database

If the `call_records` table gets no new rows, follow the path a call takes, from Microsoft Graph to SQL. The webhook subscription and the queue are created automatically. Allow 15–20 minutes after a call ends: it can take that long for Graph to notify the webhook.

1. **Is the webhook reachable?** In the web portal, go to **Administration → Service configuration → Teams calls** and select **test webhook with validation POST**, which simulates a call notification.
2. **Is the Graph subscription in place?** The importer creates and renews it, and every line it logs about it starts `[Calls Webhook]`: `Created subscription id '<id>' …`, `Renewed subscription id '<id>' … New expiry: <time>.`, and the replacement lines described under [After upgrading from a build before 1856](#after-upgrading-from-a-build-before-1856) and [Rotating the client secret](#rotating-the-client-secret). In Application Insights:

   ```kql
   traces | where operation_Name == "Office365ActivityImporter" and message contains "[Calls Webhook]"
   ```

   For subscription failures only:

   ```kql
   traces
   | where operation_Name == "Office365ActivityImporter" and message contains "[Calls Webhook] Couldn't"
   ```

3. **Is the webhook receiving notifications?** It logs each one, and queues it for the calls importer, under its own operation name:

   ```kql
   traces
   | where operation_Name == "CallRecordWebhookController"
   ```

   `CallRecordWebhookController invoked. 0 valid changes; <N> invalid changes.` means the webhook refused the notifications, usually because their `clientState` doesn't match the current client secret: see [Rotating the client secret](#rotating-the-client-secret).
4. **Is the queue being processed?** The calls importer runs inside the importer WebJob, but logs under its own operation name, with one `CallImport outcome:` line per attempt at each call (see [Calls that fail to import](#calls-that-fail-to-import-retries-pauses-and-dead-letters)):

   ```kql
   traces
   | where operation_Name == "Office365CallsImporter"
   ```

Together these tell you where in the chain the call records stop. To follow each call from the webhook to its outcome in one query, use the end-to-end query in [Monitoring → Example Log Analytics queries](Monitoring#example-log-analytics-queries). A deployment that authenticates with a certificate only, with no client secret, can't import calls at all: see [Certificate-only deployments](#certificate-only-deployments).

## Calls that fail to import: retries, pauses and dead-letters

Each attempt to import a call ends with one line starting `CallImport outcome:`, with the call ID in `call='...'` and the outcome in `outcome=...`:

| Outcome | What it means |
|---|---|
| `Saved` | The call is in SQL. |
| `NotSaved:<reason>` | The call was read but deliberately not stored, which is normal: for example `NotSaved:OutOfScope` when nobody on it is in `UserGroupsFilter`, or `NotSaved:OrganiserNotResolved` when its organiser isn't a user of this tenant. |
| `Retry:Transient` or `Retry:Systemic` | The attempt failed and a retry is queued. `Systemic` is the outage type, described below. |
| `DeadLettered:<reason>` | The call can't be imported, or has run out of retries. See the reasons below. |

**Large meetings.** Microsoft Graph returns a call record's sessions (one per connected participant) at most 60 at a time. The importer follows Graph's continuation links until it has every session, up to 500 pages (30,000 sessions). If any page of sessions can't be read, the call isn't saved at all, rather than saved with attendees missing, and it is retried as below.

**Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #861](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/861)): **sessions nobody can be attributed to.** One session that has no caller or callee, or two people neither of whom organised the call, no longer fails the whole call. It is left out and the rest of the call is saved: the outcome line includes `skippedSessions=<n>`, and a warning, `Call record '<call id>' was saved without <n> of its <m> session(s): ...`, is logged at most once every 10 minutes. A call whose every session is like that, or that has no call type, is dead-lettered at once as `NoUsableSessions` or `NoCallType` (below). Builds before 1860 fail the whole call, retry it, and dead-letter it as `CallImportRetriesExhausted` after about four hours. Two cases are not payload failures:

* A call record that comes back **without its session list** is a failed read, like a sessions page that can't be read: it is retried, with `failure=SessionPagingFailed` and the last error `... came back without its session list (sessions page 1) ...`, and, if it never comes back whole, dead-lettered as `CallImportRetriesExhausted`, which a default replay sends back.
* A call record whose session list is **empty** (`"sessions": []`) is saved without sessions.

**How a failed call is retried.** The importer re-queues a copy of the notification to arrive later, after 1, 2, 4, 8 ... minutes, at most an hour apart, rather than retrying it at once, and logs a warning:

```text
CallImport outcome: call='<call id>' outcome=Retry:Transient failure=<failure code> elapsedMs=<n>. Not imported (Transient; failed attempts used: 1 of 10 for this call, 0 of 30 outage-type). Retry 1 queued for <time>. Last error: <error>
```

The `Retry` line above shows how many attempts the call has used: 10 for a reason about the call itself, and 30 of the outage type.

The re-queued copy carries its retry count in Service Bus message properties whose names start `CallImport`, such as `CallImportRetries` and `CallImportLastError`. Because the importer **sends** to the calls queue as well as reading from it, its runtime principal needs both, which **Azure Service Bus Data Owner** already gives (see [Prerequisites → Azure RBAC roles](Runtime%20Permissions#azure-rbac-roles-data-plane)).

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
| `NoUsableSessions` | **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #861](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/861)). The call record has sessions, but nobody on any of them can be attributed: each has no caller or callee, or two people neither of whom organised the call. Dead-lettered at once, without retries. |
| `NoCallType` | **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #861](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/861)). The call record has no call type, which every saved call needs. Dead-lettered at once, without retries. |
| `CallImportRetriesExhausted` | 10 failed attempts for a reason about this call. |
| `CallImportSystemicRetriesExhausted` | 30 failures of the outage kind. If other calls imported meanwhile, the problem is with this call. |
| `CallImportRetryWindowExpired` | Still not imported 3 days after its first failure. |
| `NoOrganiserIdentity` | Microsoft Graph returned the call record without an organiser (neither `organizer_v2` nor `organizer`) on every attempt, so it couldn't be saved. Each attempt also logs a warning, `Call record '<call id>' has no organiser identity in the payload ...`. If every call does this, Graph's call record format has changed: report it as a GitHub issue. |

**Replaying dead-lettered calls.** After fixing the cause of an outage, put the dead-lettered calls back on the queue with the importer's `--replayCallDeadLetters` mode: see [Replaying the Teams calls dead-letter queue](Replaying%20the%20Teams%20calls%20dead-letter%20queue). **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #870](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/870)): or select **Reprocess** on the **Dead-lettered Teams calls** card, under **Administration → Service configuration** in the web portal, which also has **Clear...** to delete them all. See [Reprocessing or clearing from the portal](Replaying%20the%20Teams%20calls%20dead-letter%20queue#reprocessing-or-clearing-from-the-portal).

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

## How the calls webhook authenticates notifications

<a id="the-calls-webhook-no-longer-sends-the-client-secret"></a>

Microsoft Graph has to reach the calls webhook anonymously, so the webhook's only authentication is the `clientState` value. Graph sends every call notification with the `clientState` the subscription was created with, and the webhook accepts only notifications that carry the expected one.

* `clientState` is a one-way value derived from the runtime app registration's client secret: an HMAC-SHA256, keyed by the secret, of the tenant and app IDs. It is 43 characters, can't be turned back into the secret, and needs nothing configured apart from the secret.
* The web app removes `clientState` from a notification before queuing it, so queued and dead-lettered messages don't hold it.
* [Message tracing](Message%20Tracing#what-message-tracing-captures-and-what-it-never-does) never captures Microsoft Graph `/subscriptions` traffic, whose responses echo the `clientState`.
* With no client secret configured, the webhook refuses every notification: see [Certificate-only deployments](#certificate-only-deployments).

The importer keeps the subscription alive on a timer of its own, separately from the import cycle. It checks the subscription as soon as the WebJob starts and every 30 minutes after that, renews it when less than 24 hours are left, and after a failure tries again in 1, 2, 5 and 10 minutes, then every 30 minutes (`[Calls Webhook] Retry pending: the subscription check failed on attempt <N> ...`). It records which subscription it created, with a SHA-256 fingerprint of its `clientState` (never the value itself), in the `CallsWebhook` partition of the `AnalyticsState` table. Without a Storage account it can only remember that while it runs, so it replaces the subscription once each time it starts.

Builds before 1856 used the client secret itself as the `clientState`. If you upgraded from one of them, follow [After upgrading from a build before 1856](#after-upgrading-from-a-build-before-1856).

### Rotating the client secret

1. Create a new client secret on the runtime app registration, put it where the solution keeps it (Key Vault and the `ClientSecret` app setting; see [Security model → Secrets & Key Vault](Security%20Model#secrets--key-vault)), restart the web app and both WebJobs, and once everything works, delete the old secret from the app registration.
2. When the importer WebJob starts with the new secret, it notices the change and replaces the subscription straight away:

   ```text
   [Calls Webhook] Replacing call-records subscription id '<id>' with one for webhook at 'https://<web app>/api/CallRecordWebhook?cs=v1': it was created with a client secret that has since changed, so the webhook only accepts its notifications for a limited time. The new subscription is created first and the old one removed after it.
   ```

   Meanwhile the webhook keeps accepting the old subscription's notifications. It recognises the previous secret's `clientState` by the fingerprint the importer recorded, but only from the subscription the importer recorded, and for at most 24 hours after the importer noticed the rotation. It logs this at most every 15 minutes:

   ```text
   [Calls Webhook] Accepted <N> notification(s) since <time> from subscription '<id>' carrying the clientState of the client secret in use before the last rotation, recognised by the fingerprint the importer recorded. Accepted until <time> at the latest while the importer replaces that subscription. Logged at most every 15 minutes.
   ```

   That needs the solution's Storage account, which holds the fingerprint. Without one, the webhook refuses the old subscription's notifications until the importer has replaced it (`CallRecordWebhookController invoked. 0 valid changes; <N> invalid changes.`), and those calls aren't imported, so rotate at a quiet time.

A refused notification is logged as `[Calls Webhook] Refused <N> notification(s) since <time> from subscription '<id>': <reason>. ...`, followed by what the reason means. Graph isn't asked to send it again, so that call isn't imported. If you see this for the old subscription more than a day after a rotation, the importer hasn't managed to replace it: check its other `[Calls Webhook]` lines.

On builds before 1856, rotating the secret silently stopped the calls import: see [Known issues → Teams calls stop arriving after the client secret is rotated](Known%20Issues#teams-calls-stop-arriving-after-the-client-secret-is-rotated).

### After upgrading from a build before 1856

Builds before 1856 used the runtime app registration's **client secret itself** as the `clientState`. So the secret travelled in every notification Graph sent, and was stored in every message on the calls queue and its dead-letter queue. Treat it as exposed.

**What the importer does.** Graph can't change an existing subscription's `clientState`, so the importer replaces the subscription, without a gap:

1. As soon as the new build's importer starts, it creates a new subscription on the webhook URL with `?cs=v1` added, `https://<web app>/api/CallRecordWebhook?cs=v1`:

   ```text
   [Calls Webhook] Replacing call-records subscription id '<old id>' with one for webhook at 'https://<web app>/api/CallRecordWebhook?cs=v1': there is no subscription with the current clientState yet - the existing one predates it, and its clientState is the app's client secret. The new subscription is created first and the old one removed after it.
   [Calls Webhook] Created subscription id '<new id>' for webhook at 'https://<web app>/api/CallRecordWebhook?cs=v1' in <n> ms, replacing '<old id>'; expires <time>.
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

**What you do.**

1. Rotate the client secret, as described in [Rotating the client secret](#rotating-the-client-secret).
2. Remove what may still hold the old secret:
   * **The calls dead-letter queue.** Dead-lettered messages never expire. Replay the calls you still want first (see [Replaying the Teams calls dead-letter queue](Replaying%20the%20Teams%20calls%20dead-letter%20queue)), then delete what's left, with the replay's purge options or with Service Bus Explorer in the Azure portal. The active queue empties itself as the importer processes it.
   * **Message-tracing captures** taken before the upgrade, in the `message-traces` blob container of the solution's storage account, if you ever had [message tracing](Message%20Tracing#message-tracing) on.

**Rolling back** to an older build is safe: it doesn't recognise the `?cs=v1` subscription, so it creates its own on the bare URL, with the client secret as its `clientState` again, and the `?cs=v1` subscription, no longer renewed, expires within two days.

### Certificate-only deployments

The calls subscription is created with the client secret, so a deployment that authenticates with a [certificate](Certificate%20Authentication) and has no `ClientSecret` can't import calls. When the importer starts, it creates no subscription and logs this critical error:

```text
[Calls Webhook] The Teams calls import needs the runtime app registration's client secret (app setting 'ClientSecret'): the Graph subscription is created with it, and the webhook's clientState is derived from it. None is configured (certificate-only authentication), so no subscription is created and the webhook refuses every notification.
```

Configure `ClientSecret` for the calls import, or switch it off (`Calls=False`).

---

[Return to Troubleshooting](Troubleshooting) · [All topics in this guide](Troubleshooting#guide-topics)

[Next: User Import Troubleshooting](User%20Import%20Troubleshooting)
