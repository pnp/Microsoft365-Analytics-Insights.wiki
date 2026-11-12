[Troubleshooting](Troubleshooting) → [Teams and Calls Troubleshooting](Teams%20and%20Calls%20Troubleshooting) → **Replaying the Teams calls dead-letter queue**

> **Since [Stable 1856](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1856)** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)). The `--replayCallDeadLetters` mode of the **Office365ActivityImporter** WebJob is in Stable 1856 and later; earlier builds don't have it.

> **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #870](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/870)): an administrator can also reprocess or clear the dead-letter queue from the web portal, without the Kudu console. See [Reprocessing or clearing from the portal](#reprocessing-or-clearing-from-the-portal).

## When to use it

Microsoft Graph tells the solution about finished Teams calls by posting change notifications to the web app's
call-record webhook, which puts each one on the **Teams calls Service Bus queue** (the queue named by `EntityPath` in the
App Service connection string `ServiceBus`). The **Office365ActivityImporter** WebJob takes them off the queue and imports
each call from Graph into SQL.

When an import fails, the importer retries it with an increasing delay (1, 2, 4 … minutes, at most an hour) and pauses the
whole queue during an outage (see [Teams and calls troubleshooting → Calls that fail to import](Teams%20and%20Calls%20Troubleshooting#calls-that-fail-to-import-retries-pauses-and-dead-letters)).
When a call has used up its retries - or can never be imported - the notification is moved to the queue's
**dead-letter queue (DLQ)**. **Nothing takes notifications back out of the DLQ automatically**, so after an outage the calls
in it are never imported unless you replay them - and nothing ever deletes the ones that can't be.

Replay the DLQ **after you have fixed the cause** of an outage that dead-lettered calls, for example:

- SQL was unavailable for a long time (failover, firewall, paused/scaled database, expired credentials);
- the importer's app registration lost access to Graph (expired client secret or certificate, `CallRecords.Read.All`
  consent removed) - Graph answers 401/403;
- long Graph throttling (429) or Graph unavailability (503/504);
- a networking problem between the App Service and Service Bus, Graph or SQL (private endpoints, DNS, firewall);
- you upgraded from a version that gave up on failed calls after 10 quick redeliveries
  (`MaxDeliveryCountExceeded`).

**Replay soon.** Graph keeps a call record for only 30 days after the call
([Get callRecord](https://learn.microsoft.com/graph/api/callrecords-callrecord-get)). After that the call can never be
imported, however it is replayed.

How to tell there is something to replay:

- **Administration → Service health → Component health** in the web portal shows the *ServiceBus* row as *Degraded*:
  `Teams calls queue '<queue>': N active, M dead-lettered.`;
- **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #870](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/870)): **Administration → Service configuration → Dead-lettered Teams calls** in the web portal shows the same count;
- Azure portal → your Service Bus namespace → **Queues** → the calls queue → *Dead-letter message count*;
- Application Insights traces from the importer such as
  `CallImport outcome: call='…' outcome=DeadLettered:CallImportSystemicRetriesExhausted … Dead-lettering ServiceBus message ID '…': …`.

## What gets replayed, skipped or deleted

Every dead-lettered message has a **dead-letter reason**. The replay uses it as follows.

| Dead-letter reason | What it means | By default |
|---|---|---|
| `CallImportRetriesExhausted` | 10 failed attempts that were about this call | **Replayed** |
| `CallImportSystemicRetriesExhausted` | 30 failures of a kind that usually means an outage (Graph 401/403/429/503/504, SQL unreachable) | **Replayed** |
| `CallImportRetryWindowExpired` | Still failing 3 days after its first failure | **Replayed** |
| `NoOrganiserIdentity` | Microsoft Graph returned the call record without an organiser on every attempt | **Replayed**. Unless Graph now returns the organiser, the call is retried and dead-lettered again. To leave these out, replay the other reasons one at a time with `--reason` |
| `MaxDeliveryCountExceeded` | Service Bus gave up after 10 deliveries (older versions, or the importer stopping mid-import repeatedly) | **Replayed** |
| *(no reason)* | Dead-lettered by older versions because the message was not a Graph notification | **Replayed** - the importer re-checks it and, if it is still invalid, dead-letters it again as `InvalidCallNotification` |
| `InvalidCallNotification` | The message is not a Graph change notification | Skipped. `--include-invalid` replays it; `--purge-invalid` deletes it |
| `MissingCallId` | The notification has no call ID | Skipped. `--include-invalid` replays it; `--purge-invalid` deletes it |
| `CallImportNotRetryable` | The call record can never be read as it stands (for example its session list never ends) | Skipped. `--include-invalid` replays it (worth it only after an upgrade that fixes the cause); `--purge-invalid` deletes it |
| `NoUsableSessions` | **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #861](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/861)). The call record has sessions, but nobody on any of them can be attributed: each has no caller or callee, or two people neither of whom organised the call. Dead-lettered at once, without retries | Skipped. `--include-invalid` replays it (worth it only after an upgrade that fixes the cause); `--purge-invalid` deletes it |
| `NoCallType` | **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #861](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/861)). The call record has no call type, which every saved call needs. Dead-lettered at once, without retries | Skipped. `--include-invalid` replays it (worth it only after an upgrade that fixes the cause); `--purge-invalid` deletes it |

Whatever the reason, these are also **left in the DLQ**:

- **Notifications first queued more than 30 days ago.** Graph no longer has their call records, so they can never be
  imported. `--purge-unimportable` deletes them.
- **Messages already replayed 3 times.** A replayed call that fails again comes back to the DLQ with its replay count, so
  a call that can't be imported is not sent round for ever. The run lists their message IDs: investigate those calls.

**Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #861](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/861)): builds before 1860 fail a whole call when one of its sessions can't be attributed, or when it has no call type, retry it, and dead-letter it as `CallImportRetriesExhausted` after about four hours, so a default replay sends it back. Replayed into 1860 or later, such a call is saved without the sessions it can't attribute, or, if none of its sessions can be attributed or it has no call type, dead-lettered again as `NoUsableSessions` or `NoCallType`. A call record that comes back without its session list isn't one of these: it is retried, and dead-lettered as `CallImportRetriesExhausted` if it never comes back whole (see [Calls that fail to import](Teams%20and%20Calls%20Troubleshooting#calls-that-fail-to-import-retries-pauses-and-dead-letters)).

**Nothing is ever deleted unless you ask** with `--purge-unimportable` or `--purge-invalid`, or, since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860) ([PR #870](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/870)), with `--purge-all` or the portal's **Clear...**.

## Reprocessing or clearing from the portal

> **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #870](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/870)). Builds before 1860 don't have this card: use the [console replay](#how-to-run-it). The card has been tested with synthetic data, but not yet end to end against a real Service Bus namespace.

In the web portal, **Administration → Service configuration** has a **Dead-lettered Teams calls** card, under the **Teams calls** card. It shows how many call notifications are in the calls queue's dead-letter queue (**Dead-lettered calls**) and how many are waiting on the queue itself (**Waiting on the queue**): the same count as the *ServiceBus* row of **Administration → Service health**. Its two actions are carried out by the **Office365ActivityImporter** WebJob:

- **Reprocess** sends back to the queue every dead-lettered call the importer could still import, and the importer tries each one again as a new notification. It follows the default rules [above](#what-gets-replayed-skipped-or-deleted): calls that can never be imported, calls first queued more than 30 days ago (Graph no longer has their call records) and calls already sent back 3 times stay where they are. The 3 times count every replay of a notification, from the portal or the console.
- **Clear...** asks you to confirm (**Delete them permanently**), then deletes **every** dead-lettered call, whatever its reason or age, including those the importer could still import. **This cannot be undone**: those calls will never be imported. To keep the ones that can still be imported, select **Reprocess** first, and **Clear...** once it has finished.

The buttons are unavailable while a request is waiting or running, and when the dead-letter queue is empty. There is no dry run in the portal: use the console's `--dry-run` to see what a run would do first.

**How a request runs.** The portal only records the request; the importer carries it out:

1. The importer checks for a new request about once a minute, and picks it up.
2. It works on it for **at most 15 minutes**, going over the dead-letter queue again while there is more to do, and looks at no more than 100,000 dead-lettered messages in all.
3. It records what it did, and the card shows the result: how many calls were sent back, deleted and left in the dead-letter queue, why they were left, and a table **By dead-letter reason**.

If the runtime state table doesn't confirm that the importer picked a request up, for example because the table's reply was lost, the importer reads the request back. If the pick-up recorded there is its own, it carries the request out, rather than leaving it shown as **Running** with nothing working on it.

The card checks again by itself while a request is waiting or running. If a request needs more time than it gets, it finishes as **Partly done**: ask again to carry on.

| The card says | What it means | What to do |
|---|---|---|
| **Waiting for the importer** | The request is recorded, and no importer has picked it up yet. | Wait: the importer checks every minute. |
| **Running** | An importer instance picked it up and is working on it. | Wait: the importer works on a request for at most 15 minutes, then records what it did. |
| **Finished** | Everything the importer looked at was sent back, deleted or deliberately left. | Nothing. What it left, and why, is listed under the result. |
| **Partly done** | It did some of the work, then stopped: for example it ran out of time, or some calls couldn't be sent back or deleted. The card says why. | Ask again to carry on. |
| **Failed** | It did nothing, for example because the importer couldn't open the Teams calls queue. The card says why. | Fix the cause (**Administration → Service health** shows whether Service Bus can be reached), then ask again. |
| **Not picked up** | No importer picked the request up within **15 minutes**. It will never run: a request is not carried out late. | Check that the Office365ActivityImporter WebJob is running and uses this deployment's storage account, then ask again. The importer's log lines below say whether it is checking for requests. |
| **Not finished** | The importer picked it up but didn't finish it within **2 hours**: the WebJob was probably stopped or restarted part-way, so some calls may have been dealt with already. | Ask again. |

**Requirements.** The card offers its actions only when the Teams calls import (`Calls`) is on, the App Service has a `ServiceBus` connection string, and it has a `Storage` connection string. The request is kept in Azure Table storage, where the web app and the importer can both see it. Without a `Storage` connection string, the card explains that it can't pass a request to the importer: use the [console replay](#how-to-run-it) instead. Only holders of the **Portal.Administration** app role see the card (see [Portal permissions](Portal%20Permissions#what-each-permission-unlocks)).

**Where the request is kept.** In the `AnalyticsState` table of the solution's storage account: partition `CallDeadLetters`, row `LatestRequest`. Only the latest request is kept. It holds times, the action, counts and codes: no message content, call ID or user name, and not who asked. Deleting the row forgets the request. See [Runtime state reference](Runtime%20State%20Reference#runtime-state-in-azure-table-storage).

**From the console.** **Reprocess** is the console replay with its default options, `--replayCallDeadLetters`, and **Clear...** is `--replayCallDeadLetters --purge-all`; the portal repeats either while there is more to do. Use the console to see what a run would do first (`--dry-run`), to narrow a run with `--reason` or `--max`, or when the portal can't reach the importer. See [How to run it](#how-to-run-it).

**Finding the importer's log lines.** The importer logs them with its calls traces (`operation_Name == "Office365CallsImporter"`):

- When the WebJob starts: `Teams calls dead-letter requests from the portal: checked every 1 minute(s) in partition 'CallDeadLetters' of the runtime state table; each is worked on for at most 15 minutes.` Without a `Storage` connection string it logs `Teams calls dead-letter requests from the portal: not checked. ...` instead. With the calls import off, or no `ServiceBus` connection string, it logs neither, and doesn't check for requests.
- If it can't read the request from the table: `Teams calls dead-letter requests from the portal: couldn't check for one in the runtime state table (...). Tried again every 1 minute(s).`, at most once an hour as a warning.
- When it picks a request up: `Teams calls dead-letter request from the portal: reprocess (send the dead-lettered calls back to the queue) (request <id>, recorded <time>), claimed by this importer instance and worked on for at most 15 minutes. The replay's summary follows.` (or `clear (DELETE every dead-lettered call, whatever its reason or age)`), followed by the replay's own lines ([Reading the output](#reading-the-output)).
- When the table didn't confirm the pick-up, but the row read back holds it: `Teams calls dead-letter request from the portal <id>: the runtime state table didn't confirm the claim, but the row holds this instance's claim, so it stands.` If the row can't be read back, a warning says the importer `couldn't tell whether this instance's claim landed`, and it looks again at the next check.
- When it is done: `Teams calls dead-letter request from the portal <id> (reprocess) finished: succeeded after 1 pass(es); replayed 9, deleted 0, left in the dead-letter queue 3. Recorded for the portal.`

```kusto
traces
| where timestamp > ago(1d) and operation_Name == "Office365CallsImporter"
| where message startswith "Teams calls dead-letter"
| order by timestamp asc
```

No alert rule watches the dead-letter count unless you add one: the installer's [managed health alerts](Health%20Alerts#installer-managed-default-health-alerts) don't. Add the Service Bus metric alert in [Health alert rules → Infrastructure load alerts](Health%20Alert%20Rules#infrastructure-load-alerts).

## Before you start

1. **Fix the cause first.** Replaying while the outage continues only sends the calls round again.
2. **Make sure the Office365ActivityImporter WebJob is running.** The replay only puts notifications back on the queue;
   the WebJob imports them.
3. **No extra permissions or settings.** The replay reads the same `ServiceBus` connection string and authenticates the
   same way as the importer: with the runtime app registration (Entra ID), which the installer gives the
   *Azure Service Bus Data Owner* role on the calls queue (on the resource group before Stable 1859). The shared access key in the connection string is not used.
4. **Run it on the App Service** (Kudu console), so it reaches Service Bus the way the importer does - including
   through the VNet integration and private endpoint, if you use them.

## How to run it

The replay is a mode of the importer's own executable. It reads and writes only Service Bus - no SQL, no Graph - and
exits when it is done; the normal import keeps running in the WebJob meanwhile.

### 1. Open the Kudu console in the WebJob's working folder

1. Azure portal → your App Service → **Advanced Tools** → **Go** → **Debug console** → **CMD** (or **PowerShell**).
2. Change to the **running WebJob's working copy**:

   CMD:
   ```cmd
   cd /d D:\local\Temp\jobs\continuous\Office365ActivityImporter
   dir /ad /od
   rem cd into the folder listed LAST (the newest), for example:
   cd abcd1234.xyz
   ```

   PowerShell:
   ```powershell
   cd (Get-ChildItem D:\local\Temp\jobs\continuous\Office365ActivityImporter -Directory | Sort-Object LastWriteTime | Select-Object -Last 1).FullName
   ```

> **Why not `site\wwwroot\app_data\jobs\continuous\Office365ActivityImporter`?** App Service keeps the solution's settings
> and connection strings in its configuration, and Kudu writes them only into the `.exe.config` of the copy it runs
> under `D:\local\Temp\jobs\…`. The deployed copy's config has none of them, so the importer fails at start-up there with
> a configuration error.
>
> The WebJob is a singleton. If the App Service runs more than one instance and the folder above does not exist, the
> console has opened on an instance that isn't running the WebJob.

### 2. Dry run first

```cmd
SPOInsights.WebJob.Office365ActivityImport.exe --replayCallDeadLetters --dry-run
```

A dry run only **browses** the DLQ: nothing is sent, deleted or locked. It reports what a real run with the same options
would do. Add the purge options to it to see what they would delete.

### 3. Replay a few, check, then the rest

```cmd
SPOInsights.WebJob.Office365ActivityImport.exe --replayCallDeadLetters --max 20
```

Check the importer's traces (see *After replaying*) to confirm the replayed calls import, then run it without `--max`:

```cmd
SPOInsights.WebJob.Office365ActivityImport.exe --replayCallDeadLetters
```

A run replays at most 1,000 messages and looks at no more than 10,000, oldest first. Messages it skips or deletes don't
count towards the 1,000, so it walks past them to the calls behind. Repeat until a dry run reports `Would replay: 0`
and neither `Reached --max` nor `Reached the scan limit`.

### 4. Delete what can never be imported (optional)

The DLQ keeps every message it is given until someone deletes it. Messages the replay always skips stay at its head, and
every run has to look past them again - and Service health reports the queue as *Degraded* while any are there. When the
dry run shows them and you no longer need them:

```cmd
SPOInsights.WebJob.Office365ActivityImport.exe --replayCallDeadLetters --dry-run --purge-unimportable --purge-invalid
SPOInsights.WebJob.Office365ActivityImport.exe --replayCallDeadLetters --purge-unimportable --purge-invalid
```

`--purge-unimportable` deletes notifications first queued more than 30 days ago (Graph no longer has their calls).
`--purge-invalid` deletes those dead-lettered as `InvalidCallNotification`, `MissingCallId` or `CallImportNotRetryable`, and, since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860) ([PR #861](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/861)), `NoUsableSessions` or `NoCallType`.
**Deleting cannot be undone.** Both work alongside the replay in the same run, `--reason` narrows them too, and the run
logs the message ID of every message it deletes.

**Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #870](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/870)): `--purge-all` deletes **every** dead-lettered message the run looks at, whatever its reason or age, including calls that could still be imported, and replays none. It's what the portal's **Clear...** runs. Dry run it first, with the same options.

### Options

| Option | Effect |
|---|---|
| `--replayCallDeadLetters` | Required: run the replay instead of the import. |
| `--dry-run` | Count and summarise; send, delete and lock nothing. |
| `--max N` | Replay at most N messages (1-10,000; default 1,000). Skipped and deleted messages don't count. |
| `--scan-limit N` | Look at no more than N dead-lettered messages, whatever becomes of them (1-100,000; default 10 × `--max`, at least 10,000). |
| `--reason R` | Only messages dead-lettered with reason R, for example `--reason MaxDeliveryCountExceeded`. |
| `--include-invalid` | Also replay `InvalidCallNotification`, `MissingCallId` and `CallImportNotRetryable` messages, and, since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860) ([PR #861](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/861)), `NoUsableSessions` and `NoCallType`. |
| `--purge-unimportable` | **Delete** messages first queued more than 30 days ago. |
| `--purge-invalid` | **Delete** `InvalidCallNotification`, `MissingCallId` and `CallImportNotRetryable` messages, and, since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860) ([PR #861](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/861)), `NoUsableSessions` and `NoCallType`. Not with `--include-invalid`. |
| `--purge-all` | **Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)** ([PR #870](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/870)). **Delete** every dead-lettered message the run looks at, whatever its reason or age, and replay none; with `--reason`, every one dead-lettered for that reason. Like any run it stops at the scan limit: run it again, or raise `--scan-limit`, to delete the rest. Not with `--include-invalid`. |

Anything else on the command line - including a mistyped option such as `--dryrun` - is refused, and nothing is read or
changed. So is anything that looks like a replay command line but isn't one - a mistyped switch such as
`--replay-call-dead-letters` (anything starting `--replay`), the options above without `--replayCallDeadLetters`, an
option written with a single hyphen or a slash (`-replayCallDeadLetters -dry-run`, `/replayCallDeadLetters`), or one whose
`--` copying and pasting turned into an en or em dash (`–replayCallDeadLetters`): each is refused with exit code 2 rather
than starting a second importer alongside the WebJob. Options always begin with two hyphens; their names are not
case-sensitive.

### Running it as a WebJob instead

If you can't use the Kudu console, upload a temporary **triggered** WebJob: a zip containing the contents of
`Office365ActivityImporter.zip` (the `.exe` at the root of the zip) plus a `run.cmd` (saved **without** a UTF-8 BOM) at the
same level:

```cmd
SPOInsights.WebJob.Office365ActivityImport.exe --replayCallDeadLetters --dry-run
```

Run it from the **WebJobs** blade and read its log there; change `run.cmd` for the real replay. Kudu writes the App
Service settings into a triggered WebJob's config the same way. **Delete the WebJob afterwards**, so nobody replays - or
purges - the DLQ by accident.

## Reading the output

Sample dry run with `--purge-unimportable`:

```text
Teams calls dead-letter replay: reading the dead-letter queue of Service Bus queue 'contoso-calls'.
Teams calls dead-letter replay starting (dry run): replaying at most 1000 message(s) and looking at no more than 10000, DELETING those first queued over 30 days ago.
Teams calls dead-letter replay: message '00000000000000000000000000000022' (dead-lettered as 'CallImportRetriesExhausted') has been replayed 3 times and dead-lettered again each time, so it is left in the dead-letter queue.
Teams calls dead-letter replay - DRY RUN: nothing was sent, deleted or locked.
Scanned: 12 dead-lettered message(s) (scan limit 10000).
Would replay: 9 (limit 1000).
Would delete: 1.
  1 x first queued over 30 days ago - Graph no longer has the call record (--purge-unimportable)
Skipped (left in the dead-letter queue): 2.
  1 x never importable as it stands (malformed, no call id, or not retryable) - --include-invalid replays these, --purge-invalid deletes them
  1 x already replayed 3 times
Failed (left in the dead-letter queue): 0.
Replayed 3 times already, so not replayed again (message ids): 00000000000000000000000000000022.
By dead-letter reason:
  CallImportRetriesExhausted: 1, first queued 2026-10-19 09:00 to 2026-10-19 09:00 UTC
  CallImportSystemicRetriesExhausted: 6, first queued 2026-10-20 09:00 to 2026-10-20 14:00 UTC
  MaxDeliveryCountExceeded: 4, first queued 2026-09-07 09:00 to 2026-10-10 11:00 UTC
  MissingCallId: 1, first queued 2026-10-21 09:00 to 2026-10-21 09:00 UTC
By age since first queued: under 1 day 0; 1-7 days 8; 7-30 days 3; over 30 days 1.
```

A real run also prints one line per message it replays or deletes:

```text
Teams calls dead-letter replay: deleted dead-lettered message '00000000000000000000000000000021' (dead-lettered as 'MaxDeliveryCountExceeded', first queued 2026-09-07 09:00:00Z): Graph no longer has its call record.
Teams calls dead-letter replay: replayed message '00000000000000000000000000000000' (dead-lettered as 'CallImportSystemicRetriesExhausted', enqueued 2026-10-20 09:00:00Z) as '11111111111111111111111111111111' - replay 1 of at most 3.
```

| Line | Meaning |
|---|---|
| `Scanned` | Dead-lettered messages looked at in this run (at most the scan limit). |
| `Replayed` / `Would replay` | Sent back to the calls queue and deleted from the DLQ (dry run: would be), out of at most `--max`. `… could not then be deleted from the dead-letter queue` means the copy was sent but the original stayed; a later run may send it again, which is harmless (see *Risks*). |
| `Deleted` / `Would delete` | Only with a purge option: deleted from the DLQ because it can never be imported. `Couldn't delete` messages are left in the DLQ. |
| `Skipped` | Left in the DLQ, with why. |
| `Failed` | Could not be sent to the queue; left in the DLQ. |
| `Reached --max` / `Reached the scan limit` | The run stopped at a limit you set (or the default): there may be more - run it again. |
| `Reached the end of the dead-letter queue. The N message(s) it left there kept coming round …` | The run read everything. On a run longer than the queue's lock duration (a minute by default) the messages it leaves in the DLQ come round again as their locks lapse, so it checks that nothing lies beyond what it has read - and browses the DLQ once for any message it went past while something else had it locked - and finishes normally. |
| `STOPPED EARLY` / `Stopped early: …` | The run gave up before it had looked at all it should have - 5 sends failed in a row, the DLQ couldn't be read, it was cancelled, messages it skipped kept losing their locks before it could get past them to messages it had **not** yet read (delete what can never be imported, or narrow the run with `--reason`, then run it again), or messages it hasn't read stayed locked by something else, such as another replay or Service Bus Explorer (run it again once they are free). |
| `By dead-letter reason` / `By age` | What is in the part of the DLQ the run looked at. *First queued* is the earliest time the message shows it was on the queue. |

The exit code (`echo %ERRORLEVEL%` in CMD, `$LASTEXITCODE` in PowerShell) is **0** when everything the run looked at was
replayed, deleted as asked or deliberately skipped (reaching `--max` or the scan limit included); **1** when a send or
delete failed, the queue couldn't be opened or read, the run was cancelled, or it **stopped early**; and **2** when the
command line was wrong (nothing was read or changed).

The same lines go to Application Insights with the importer's calls traces:

```kusto
traces
| where timestamp > ago(2h) and operation_Name == "Office365CallsImporter"
| order by timestamp asc
```

## After replaying

- Watch the importer import the calls: traces starting `CallImport outcome:` with `outcome=Saved` for each call
  imported (or `outcome=NotSaved:<reason>` for a call it read but deliberately didn't store). A call that fails again is
  retried with back-off as a new notification would be (`outcome=Retry:<kind>`); look for `Teams calls import paused …`
  if the cause is not fixed. See [Teams and calls troubleshooting → Calls that fail to import](Teams%20and%20Calls%20Troubleshooting#calls-that-fail-to-import-retries-pauses-and-dead-letters)
  for a query.
- Re-check **Service health** or the queue's dead-letter count.
- What the replay skips stays in the DLQ. Delete what can never be imported with `--purge-unimportable` and
  `--purge-invalid` (dry run first). Look into the calls replayed 3 times before deleting them yourself with
  **Service Bus Explorer** in the Azure portal (Service Bus namespace → Queues → the calls queue → Service Bus Explorer →
  Dead-letter).

## Risks

- **Duplicates are safe.** A message is deleted from the DLQ only after its copy is on the queue (at-least-once). If the
  run is interrupted, or deleting fails, a notification can be replayed twice. Importing a call replaces any copy of it
  already saved, matched on its Graph call ID (unique in `call_records`), in one transaction, so a duplicate leaves one
  copy of the call. It costs one more Graph read of the call record and rewrites that call's rows.
- **Purging cannot be undone.** The purge options delete messages; only use them after a dry run with the same options.
  They delete only what can never be imported: a notification is treated as over 30 days old only when the message itself
  shows it was already on the queue then.
- **Retries restart.** Each replayed notification gets the importer's full retry allowance again (up to 3 days of
  back-off). Fix the cause first, or the calls are retried and dead-lettered again - at most 3 replays per notification.
- **Load.** The importer imports at most 10 calls at a time, and pauses the queue by itself during an outage. Replaying
  thousands of calls adds that many Graph call-record reads; use `--max` to replay in steps if you are worried about
  Graph throttling.
- **Locks.** A real run locks the messages it looks at (PeekLock), and keeps the ones it skips locked until it finishes,
  so that it can get past them. Service Bus's lock lasts a minute by default; the run carries on past messages whose locks
  lapse and come round again, and stops early (exit code 1) only if they keep doing so while unread messages lie behind
  them. At the end it puts back what it still holds - or, if it is killed or you press Ctrl+C, they go back by themselves
  when their locks lapse, within that minute.
  Each lock adds one to the message's delivery count; the dead-letter queue has no delivery limit, so this has no effect.
- **Privacy.** The output never contains a notification's content - only message IDs, dead-letter reasons, times and
  counts. A replayed copy keeps the original's content unchanged. Notifications queued by releases before 1856 still
  carry the webhook's `clientState`, which on those releases was the runtime app registration's **client secret**; from
  1856 the web app removes it before queuing. See
  [Teams and calls troubleshooting → After upgrading from a build before 1856](Teams%20and%20Calls%20Troubleshooting#after-upgrading-from-a-build-before-1856)
  for what to do with messages that still hold it.
