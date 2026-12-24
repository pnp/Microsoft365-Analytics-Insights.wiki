[Troubleshooting](Troubleshooting) → **Usage Reports and Email Troubleshooting**

This page is for administrators whose Microsoft 365 usage reports (Teams, Outlook, OneDrive, SharePoint, Viva Engage and Microsoft 365 apps activity) or sent-email data stop arriving or look wrong. It explains each error the importer logs and what to do, including the one-off deletion of placeholder users after upgrading to Stable 1856. It describes Stable 1856 and later. On an older build, check [Known issues → Fixed issues](Known%20Issues#fixed-issues-upgrade-to-resolve) first: upgrading may be the fix.

The **Office365ActivityImporter** WebJob reads the daily usage reports once a day, in the background at the end of an import cycle, and the weekly SharePoint site usage report on a schedule of its own. Sent emails are read in each cycle's Graph import, when that import is switched on. **Since Stable 1875** ([PR #1122](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1122)): they are read at the end of each cycle, after every other import, and for a limited time.

On this page:

* [Usage reports are refused because identities are concealed](#usage-reports-are-refused-because-identities-are-concealed)
* [Placeholder users from concealed usage reports are deleted after upgrading](#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading)
* [SharePoint site usage (weekly report) isn't updating](#sharepoint-site-usage-weekly-report-isnt-updating)
* [Other usage-report messages](#other-usage-report-messages)
* [Sent emails: a mailbox is read again from the start, or its first read takes several cycles](#sent-emails-a-mailbox-is-read-again-from-the-start-or-its-first-read-takes-several-cycles)
* [Sent emails are behind on a large tenant](#sent-emails-are-behind-on-a-large-tenant)
* [A Microsoft Graph page has no value collection](#a-microsoft-graph-page-has-no-value-collection), which any import that reads Microsoft Graph can report

## Usage reports are refused because identities are concealed

**Symptom.** Microsoft 365 usage-report data (Teams, Outlook, OneDrive, SharePoint, Viva Engage, Microsoft 365 apps) stops arriving, and each daily run logs an error for every report, for example:

```text
Teams user activity: IMPORTANT: usage reports have associated user email concealed - every one of the 1,234 row(s) TeamsUserUsageLoader returned from Graph had a concealed (hashed) identity, because the tenant has 'Display concealed user, group, and site names in all reports' turned on. Nothing was saved for this report: the rows cannot be linked to real users, and importing them would create one placeholder record per row. To import this data, turn that setting off in the Microsoft 365 admin centre (Settings > Org settings > Services > Reports). See the Office 365 Advanced Analytics Engine prerequisites. The other activity reports are unaffected. Retrying sooner cannot help, so this report is tried again with the next once-a-day run of this phase.
```

followed by a summary that starts `Activity reports did NOT fully import` and names each report as `(identities concealed)`.

**Cause.** The tenant's Microsoft 365 reports setting **Display concealed user, group, and site names in all reports** is on. It is on by default for new tenants. Microsoft Graph then still answers normally, but replaces every user name (and Viva Engage group name) with a hash. Those rows can't be linked to anyone: importing them would create one placeholder user per licensed account, the "two users for the same activity" effect described in [Prerequisites](Prerequisites#tenant--subscription-configuration). Builds before 1856 did import them: see [Placeholder users from concealed usage reports](#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading).

**What the importer does.** When every identity in a report is concealed, it saves nothing for that report and logs the error above. It stops downloading the report's other dates as soon as one whole date comes back concealed (`<report>: every identity Graph returned for <date> is concealed (hashed), so the report cannot be imported; not downloading its remaining dates.`). When only some rows are concealed, it skips those and saves the rest: `<report>: skipping <N> of <M> row(s) whose identity Graph returned concealed (hashed); they cannot be linked to a real user or group. The other rows are saved normally.` The other reports are unaffected, and the once-a-day schedule still applies, so a refused report is tried again with the next daily run rather than on every cycle.

**What to do.** In the [Microsoft 365 admin center](https://admin.microsoft.com), go to **Settings → Org settings → Services → Reports** and clear **Display concealed user, group, and site names in all reports**. See [Microsoft's guidance](https://learn.microsoft.com/en-us/office365/troubleshoot/miscellaneous/reports-show-anonymous-user-name). The importer picks the data up at its next daily run. To try sooner, delete the `ImportSchedule` row `UserActivityLastImported` (see [Runtime state reference → Forcing a re-import](Runtime%20State%20Reference#forcing-a-re-import-clearing-the-last-run-flags)).

## Placeholder users from concealed usage reports are deleted after upgrading

**Affects:** tenants where the reports setting **Display concealed user, group, and site names in all reports** was on while a build before 1856 imported usage reports.

**Background.** Builds before 1856 imported each concealed (hashed) identity in a usage report as if it were a person. They created a `dbo.users` row named after the hash, and stored that identity's usage-report rows against it. That's the "two users for the same activity" effect described in [Prerequisites](Prerequisites#tenant--subscription-configuration). Builds from 1856 don't create these rows ([above](#usage-reports-are-refused-because-identities-are-concealed)), and their activity importer deletes the ones already in the database, together with their usage-report rows.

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

* **Every cycle, automatically.** It runs in each cycle of the activity importer (the `Office365ActivityImporter` WebJob): after that cycle's user, audit and other imports, and before the once-a-day usage-report import starts. It runs whether or not the usage-report import is turned on, so a tenant that has since turned that import off is cleaned up too.
* **In batches, a slice per cycle.** Each batch is one transaction, so it deletes all of its users and their usage-report rows, or nothing. Each run has a **2-minute budget**: no new batch starts after 2 minutes, but a batch that is already running is allowed to finish, and the first batch always runs. The checks before the first batch, which find the placeholders and the data that refers to them, have a separate **10-minute budget**: if they run out of it, the run stops before any batch, changes nothing, and tries again an hour later. So a run can take longer than 2 minutes, and a large backlog is spread over several cycles. Each run starts again from the rules above, so an interrupted run simply carries on next time.
* **Out of the way of other writers.** It takes the users-and-licences lock without waiting for it. If another writer holds the lock (the user import, perhaps on another instance, or a one-person refresh), it skips that cycle. It also waits while the once-a-day usage-report import runs in the background, because that import is the only other writer of the rows it deletes.
* **Retries and idle checks.** After a failed batch, it tries again an hour later, with smaller batches for a while. When nothing is left to delete, it looks again once every 24 hours.

<details>
<summary>How batches are sized, and how long a cleanup takes</summary>

Batches are auto-sized: the sizing aims for about 10 seconds a batch, plans against a 30-second limit, and has a 90-second command timeout. Neither figure is a guarantee: an occasional slow batch can take longer. A batch that reaches 90 seconds is cancelled and rolled back. A batch that times out halves the largest batch the cleanup will plan, and so does a step up to a much larger batch that overruns the 30-second limit. That limit doubles back once every 24 hours without another size-related failure. Batches that keep overrunning at a size that used to fit can set the limit too.

**How long it takes.** As an illustration, not a promise, here is one synthetic test of the cleanup in Stable 1856: a directory of 200,000 users with 5,000 placeholders, each with 30 days of rows in all nine tables. The cleanup deleted all 5,000 placeholders in 33.9 seconds, in 8 batches: about 148 users a second. The batches took between 1 and 6.4 seconds each (median 5.7), and their size settled at 1,000 users. Your rate depends on how many rows each placeholder has, and on the database's disk and transaction-log capacity. A busy or small database can be much slower. Whatever the rate, a large backlog is cleared a slice at a time, over as many cycles as it needs.

</details>

**Turning it off.** On the App Service, under **Configuration → Application settings**, add **`CleanUpConcealedIdentityUsers`** with the value `false` before the new build's WebJobs start. See [Importer tuning reference → Tuning & advanced](Importer%20Tuning%20Reference#tuning--advanced). `false` turns it off, and `true`, or a missing or empty setting, leaves it on; letter case doesn't matter. Any other value, such as `0`, `no`, `off` or a typo, isn't understood: because the delete can't be undone, the cleanup then **fails closed** and stays off, and the importer logs an error about it (below). So set exactly `true` or `false`. It's a runtime setting, not part of the installer's saved configuration. The installer keeps it when you upgrade, because the installer keeps app settings it doesn't manage. The importer reads it when it starts, so if you change it while the importer is running, restart the WebJob. Turning the cleanup off stops further deletions; it doesn't bring back what was already deleted. Once the importer has started, it logs one of these the first time it reaches the cleanup:

```text
Concealed-identity user cleanup is turned off by the CleanUpConcealedIdentityUsers=false app setting: placeholder users that older versions created from concealed usage-report identities are left in the database.
```

```text
Concealed-identity user cleanup is turned OFF: the CleanUpConcealedIdentityUsers app setting is '<value>', which is neither true nor false, so it is ignored and the irreversible delete fails closed. Set it to true to run the cleanup, or to false to switch it off for good (and silence this message).
```

The second is an error, logged once each time the importer starts, when the value isn't `true` or `false`.

**Messages.** Each run writes at most one line to the activity importer's log (see [Getting problem logs](Troubleshooting#getting-problem-logs)). Numbers are shown as `<N>`.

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

## SharePoint site usage (weekly report) isn't updating

The SharePoint site usage report is weekly: the importer stores the report Microsoft Graph refreshes on **Sunday**. Graph offers only its newest refresh, so a Sunday that isn't downloaded while it is the newest is lost for good. So the weekly report has a schedule of its own, separate from the daily reports' once-a-day one, and checked on every cycle:

* **Sunday's report isn't published yet.** It waits until it can be, then tries every hour until it is stored, and says so: `SharePoint sites weekly usage: Graph returned <N> row(s), <M> with a usable site URL, but none of those had a Sunday refresh date (newest refresh date: <date>). Not recording a data-success stamp; retrying at <time> UTC, then every 60 minutes until Sunday's report is stored - on its own schedule, not the daily reports' once-a-day one.`
* **Site names are concealed.** With the setting described above turned on, Graph returns sites with no URL and an all-zero site ID, so they can't be identified. The importer logs `IMPORTANT: SharePoint Site Usage: <N> of the <N> row(s) Graph returned have no site URL and a blank or all-zero site id, which is how Graph reports sites while the tenant has 'Display concealed user, group, and site names in all reports' turned on. Those sites cannot be identified, so their rows were skipped without being looked up. ...`. It doesn't download the whole report every hour for nothing: while Sunday's report is still the newest Graph offers, it tries again every 4 hours, so that turning the setting off in time still saves that week; otherwise it waits at least a day, and until the next Sunday's report can have been published.
* **A download fails.** It is retried in 60 minutes, whether or not the daily reports are due. A page Graph returns in a form that can't be read, or without its `value` collection, fails that download (`SharePoint Site Usage: Graph returned page <N> of the report in a form that could not be read. Nothing from this report was saved; it is retried on a later cycle.`).

The weekly report's next attempt is kept in the `ImportSchedule` partition of `AnalyticsState`, row `UserActivityReportNextAttemptUtc:SharePointSitesWeeklyUsageReportLoader`. Deleting that row lets it try again on the next cycle, unless it stored a report in the last 24 hours.

## Other usage-report messages

* `<report>: Graph returned <N> extra row(s) for a user or group it had already reported for <date>. Kept the last row for each; the report is otherwise unaffected.` Information only. Graph sometimes sends two rows for the same person on one date: OneDrive, for example, identifies an owner by sign-in name alone, so a re-hired owner can appear twice.
* `Reading all activity reports from 25 days back (the UsageReportsDaysBack setting; the audit import's DaysBeforeNowToDownload window is separate)...` The daily usage reports have their own look-back, `UsageReportsDaysBack`. See [Importer tuning reference → Tuning & advanced](Importer%20Tuning%20Reference#tuning--advanced).

## Sent emails: a mailbox is read again from the start, or its first read takes several cycles

**A rejected checkpoint recovers by itself.** The sent-email import keeps a Microsoft Graph delta token per mailbox. When Graph refuses one as expired or reset, the importer discards it and reads that mailbox's Sent Items again from the start:

```text
Sent emails: Microsoft Graph rejected the stored sync checkpoint for 'user@contoso.com' (...): it has expired, or Graph has reset synchronisation. Discarding it and reading this mailbox's sent items again from the start; messages already imported are recognised by their Graph message id and skipped.
```

Only a refusal of the stored checkpoint itself (HTTP `410`, `syncStateNotFound` or `Request_UnsupportedQuery`, or for a saved continuation link any `400` or `410`) discards it. Throttling, `401`/`403`, server errors and timeouts keep it.

**Reads are bounded.** One mailbox read returns at most **1,000 messages per import cycle**, or **200** when message bodies are read for sentiment scoring. So the first read of a large Sent Items folder, or a read from the start after a rejected checkpoint, is spread over several cycles. Each cycle saves its messages first, then records where it stopped, under `SentEmailsNextPage-<UPN>` in the `SentEmails` partition of `AnalyticsState`, and the next cycle carries on from there. The mailbox's delta token is only saved once the messages it covers are in SQL. Ordinary incremental reads fit in one cycle and are unaffected.

## Sent emails are behind on a large tenant

**Since Stable 1875** ([PR #1122](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1122)). Look for `SentEmailTimeLimit:` in the importer log:

| Reason | What it means |
|---|---|
| `reason=limitReached` | Normal. The import used its time and carries on in the next cycle. |
| `reason=throttledPastLimit` | Microsoft Graph asked the importer to wait for longer than the time left. The import carries on in the next cycle. |

Neither is an error, and no mail is lost. A full round of mailboxes takes about `toRead ÷ read` cycles. If that is too slow, raise [`SentEmailMaxMinutesPerCycle`](Importer%20Tuning%20Reference). The trade-off is that audit, Copilot and cost data then arrive less often.

## A Microsoft Graph page has no value collection

Microsoft Graph returns lists a page at a time, each page's rows in a `value` collection. Occasionally Graph answers a page with `200 OK` but no `value` (or `"value": null`, or an empty body).

The importer treats such a page as a **failed page**, exactly like an HTTP error: the read stops there, no checkpoint is saved past it, and the import is retried on the next cycle. You'll see one of these:

| Message | Where |
|---|---|
| `Page <N> of <type> came back without its 'value' collection. Will not retry page & returning results upto the previous page.` | Any import that pages through Graph, when it can keep the pages it read before. |
| `Page <N> of <type> came back without its 'value' collection. Failing the load rather than returning a partial result.` | Imports that must have every page, such as the daily usage reports and the Copilot usage reports. |
| `Graph answered page <N> with no 'value' collection, so the rows on that page are unknown.` | The error carried with the failure, for example `User import - the /users/delta read stopped on page <N> (Graph answered page <N> with no 'value' collection, so the rows on that page are unknown.) after <M> user(s). ...` |
| `Graph returned sent-items page <N> without its "value" collection.` | The sent-email import, for one mailbox. |
| `Graph returned page <N> without its 'value' collection.` | The Copilot interaction-history import, for one person. Their progress isn't moved forward. |
| `SharePoint Site Usage: page <N> of the report came back from Graph without its "value" collection. Nothing from this report was saved; it is retried on a later cycle.` | The weekly SharePoint site usage report. |

**What to do.** Nothing, if it happens now and again: it is a transient Graph fault, and the next cycle reads the page again. If the same import reports it on every cycle, [open a GitHub issue](https://github.com/pnp/Microsoft365-Analytics-Insights/issues) with the message, after removing any user names.

---

[Return to Troubleshooting](Troubleshooting) · [All topics in this guide](Troubleshooting#guide-topics)

[Previous: User Import Troubleshooting](User%20Import%20Troubleshooting) · [Next: Web Tracking Troubleshooting](Web%20Tracking%20Troubleshooting)
