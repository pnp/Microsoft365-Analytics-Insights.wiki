# Health Alerts

Once everything is running, we highly recommend creating alerts for the system to monitor health & be able to respond to problems, should they happen.

> Health alerts are part of the broader [Monitoring](Monitoring) guidance. For diagnosing *slow* imports and database growth, see [Monitoring system performance](Monitoring%20System%20Performance).

> Prefer a single at-a-glance view first? The web portal has **Administration → Service health**, which answers "is it working?" without opening Azure — it shows import liveness, an exceptions overview, per-component health and data freshness, reading (via `api/Health`) the same App Insights signals these alerts use. Alerts are how you get *told* when something breaks; Service health is the pull/at-a-glance board. See [The web portal](Web%20Portal) for how the portal is laid out.


If something like this happens, you need alerts to warn you before the imports stop working.

We're going to monitor the following metrics & problems:

## Installer-managed default health alerts (pending release)

For a field-by-field explanation of the installer settings, especially **"Alert after no heartbeat (minutes)"**, see [Installer health monitoring](Installer-health-monitoring).

Merged into `dev` in [PR #760](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/760), but not yet released.

The proposed monitoring phase provisions one email action group and **up to seven severity-2 Azure Monitor rules**. It combines independent importer liveness, SQL/schema and credential checks with selected failure/capacity alerts. It is **not proof of successful imports or complete proactive-health coverage**. Monitoring provisioning is best-effort: installation continues if that step fails, but the operator must repair the failure before relying on alerts.

In **Hosting & services**, enable monitoring, enter one notification email and select a missing-heartbeat threshold of **15–1440 minutes** (default **15**). New wizard configurations enable monitoring and require an email or explicit opt-out before installation. Existing saved configurations that do not contain `HealthMonitoring` remain opted out: upgrading the installer does not silently add billable alert rules.

The saved settings have this shape; all example values are fictional:

```json
"HealthMonitoring": {
  "Enabled": true,
  "NotificationEmail": "operator@contoso.example",
  "MissingHeartbeatMinutes": 15
}
```

The Activity importer rule is needed when any non-web-traffic import is selected; the App Insights importer rule is needed only for **Web traffic**. The jobs emit `ImporterHeartbeat` once per minute, including during long cycles and the web-traffic startup stagger. `ProcessStartedUtc` identifies a first cycle that never completes; `LastCycleUtc` and `LastCycleDurationSeconds` are omitted until an actual cycle completes. A deliberately disabled web-traffic importer does not emit a heartbeat. If you change `ImportJobSettings` directly in Azure, update and rerun the installer configuration or adjust the corresponding alert too: the alert rules do not automatically discover runtime toggle changes.

When enabled, each importer independently checks SQL and its runtime credential immediately and every five minutes. Each check has a 30-second budget; timed-out work cannot multiply into overlapping probes or suppress the other check/heartbeat. New `HealthCheck` diagnostics use fixed reasons rather than copying exception messages or credentials.

SQL connects only to the configured database, checks read-only metadata and compares this build's exact migration-history membership/context. It does not apply migrations, open `master`, scan fact tables or attempt a write. Matching history is not proof of effective write permissions or arbitrary manual DDL integrity.

The credential check requests a fresh Graph token rather than trusting the importer's cached token. Success proves authentication now, **not API permissions or future validity**. The actual running certificate supplies expiry: below 14 whole days is degraded, below three unhealthy. **Proactive client-secret expiry remains unknown**; an access token's lifetime is not the secret's expiry. The Health page shows that limitation and treats stale success older than 30 minutes as unknown/degraded.

**A valid client-secret deployment does not get a Healthy credential baseline.** With these checks enabled, unknown secret expiry keeps the credential component **Degraded even after successful token acquisition**. If everything else is healthy, the overall component-health rollup therefore remains Degraded too. This is the intentional expiry-visibility limitation, not proof that the secret is invalid or expired. Read the stated reason and check the credential's expiry separately in Entra before treating this status as an authentication failure.

| Managed rule | Trigger |
|---|---|
| One combined rule per selected importer (at most two) | Missing heartbeat; no completed loop for over 24 hours, including a long first cycle; latest failed SQL/credential check; known certificate expiry below 14 days; expected check telemetry missing for over 30 minutes. |
| Recorded SQL/Teams permission failures | More than ten SQL exceptions/hour, more than two logged full/read-only/capacity failures/ten minutes, or the explicit existing Teams-user permission failure. |
| SQL CPU | Average above 90% for one hour. |
| SQL storage | Above 90% for 15 minutes. |
| App Service plan CPU | Average above 90% for one hour. |
| App Service plan memory | Average above 90% for one hour. |

Rules evaluate every five minutes. Per-job KQL has a maximum two-day horizon. SQL CPU is not DTU data/log IO; plan metrics cover the **whole shared plan**, not only this app. Only the heartbeat threshold is configurable here; other thresholds are documented installer-owned defaults. Unsupported native metrics surface a provisioning failure rather than being silently accepted.

Rules can fire before initial telemetry arrives; use planned-deployment suppression. For heartbeat triage, this simplified query returns a failing row even if a job has **never** emitted a heartbeat; it is not the complete managed health query:

```kusto
customEvents
| where timestamp > ago(15m)
| where name == "ImporterHeartbeat"
    and tostring(customDimensions.JobName) == "Office365ActivityImporter"
| summarize Heartbeats = count()
| where Heartbeats == 0
```

For this query the trigger is **Table rows > 0**, not zero. Substitute `AppInsightsImporter` to inspect that job. An incident is not detected exactly at the threshold: allow an additional evaluation interval and telemetry-ingestion delay. Telemetry delivery failures can look like a stopped process; confirm Application Insights ingestion before concluding the importer died.

**Ownership and opt-out.** Deterministic names and a dedicated deployment-ownership tag prevent adoption of similarly named operator resources. An unowned collision or denied inventory read blocks monitoring updates before writes. Reruns reconcile owned definitions, recipient and thresholds; portal customisations to those rules are overwritten, so use separately named custom rules for operator policy. Deselecting a workload disables its old owned rule. Opting out disables owned log/metric rules and removes their notification actions while retaining the group. It also writes `EnableDefaultHealthChecks=false`; probes stop when the updated host configuration loads. Basic heartbeats and ordinary telemetry remain. Unknown/unowned resources are not changed or deleted.

**Cost and operating-hours policy.** Earlier opted-in heartbeat-only feature builds gain the expanded rule set on upgrade. Azure Monitor evaluation, ingestion and retention may bill: two running jobs produce approximately 2,880 periodic heartbeats and 1,152 check events/day, plus cycle-completion pulses/restarts. Up to three log and four metric rules evaluate every five minutes. These bounds are **not a currency cap**; review current pricing and retention policy. For deliberate shutdowns or nightly Always On policy, use an alert processing rule or opt out. Suppression does not prove health.

**Coverage still absent:** no nonzero per-feed freshness guarantee, general exception-spike rule, external web-availability test, independent Service Bus/dead-letter/Key Vault/Storage/DNS probe or complete Graph/Activity permission validation. Quiet or disabled feeds need an explicit freshness policy. Redis is retired and is not reintroduced as a dependency. The separate manual guidance below still matters.

**Acceptance before relying on notifications:**

1. Confirm the installer monitoring step succeeded; inspect owned rule scopes, enabled state and recipient.
2. Confirm expected heartbeat **and health-check** events, and inspect actual Azure rule evaluation rather than relying on local KQL parser tests.
3. Only with an explicitly authorised disposable target and recipient, test the action group and confirm delivery, including subscription/filtering requirements.
4. With separate permission to interrupt that disposable job, stop/restart one importer without stopping the other and confirm firing/recovery after evaluation/ingestion delay.
5. Repeat owned-rule update, workload deselection and opt-out; verify configuration reload, maintenance suppression and preservation of separately named custom rules.

These live alert-firing and email-delivery checks are an operator acceptance gate; synthetic provisioning tests do not prove that a notification arrived.

## Data flow health status

* No recent data from App Insights (web tracker)
* No recent data from the Microsoft 365 Activity API
* Issues writing data into SQL

## Infrastructure KPIs for capacity monitoring

* App Service Plan
* SQL Database
* Service Bus (only relevant if the Teams calls import is enabled)

## Permissions

* Access-denied errors caused by an expired Entra ID (AAD) app secret

Most of these we can configure with Application Insights alerts.


Rules allow us to be notified when specific events occur.

## Walk-through: alert for "no recent web-tracker data"

Example: create a rule to check if there's no recent data into App Insights from the web tracker.

Why might this happen? A bad deploy of a new tracker version, for example. It probably won't happen, but it could for many reasons potentially; we need to know if this happens ASAP so we can fix it.

Create a new rule & add a condition:

![Graphical user interface, text, application, email Description automatically generated](media/monitoring-permissions-2.png)

The signal for the condition will be "Custom log search" meaning, from the results of an Application Insights query.

For the query we just want `pageViews`, nothing else.

For the alert logic, in this case, we want to know when no hits are arriving "for X time". That is obviously going to be enough time that it's clear there's a problem instead of just inactivity, so let's say "48 hours".

If there's been no hits at all in 48 hours on any sites, then the chances are there's something wrong – you may have your own ideas what X may need to be, but in this example, our alert will look like this:


Use **Number of results = 0** over your chosen window. For example:

```kusto
pageViews
| where timestamp > ago(48h)
```

Choose a window long enough to allow normal weekends/low traffic. Absence of browser traffic is not by itself proof that an importer stopped; pair this with cycle-completion and infrastructure checks.

Save the trigger.

Next up: define an action when the trigger is hit, which we do with "action groups", which is basically a way of configuring a collection of things to happen when a trigger is hit. You pre-save an action group & associate it to an alert.


From an alert, this is now selectable.


Now add the alert details...


...and create. It will now be active.

## Add another alert (repeatable procedure)

The walk-through above is one example; every alert in this guide is created the same way. Two shapes cover everything.

**One-time — create a default action group.** An *action group* is the "who to tell" (email, SMS, Teams/webhook, Logic App). Create one under **Monitor → Alerts → Action groups** (for example `M365-Analytics-alerts`) with an email receiver, then reuse it for every rule so recipients are configured in one place.

**Add a log-search (KQL) alert** — for the custom-event / exception rules (most of this page):

1. Open the **Application Insights** resource → **Logs**, paste the query and confirm it returns rows.
2. Click **New alert rule** at the top of the Logs blade — the query carries over as the condition.
3. **Measurement**: aggregate *Table rows* / *Count*; set the threshold and the **Aggregation granularity** + **Frequency of evaluation** to match the window (e.g. 30 min for liveness, 24 h for a stalled cycle).
4. For "alert when there are **no** rows" rules (a stalled import, no heartbeat), use *Number of results* **= 0** with the window as the evaluation period.
5. **Actions** → select the default action group. **Details** → name + severity → **Create**.

**Add a metric alert** — for capacity rules (SQL DTU, App Service CPU, Service Bus dead-letter):

1. Open the resource (SQL DB / App Service Plan / Service Bus) → **Alerts → New alert rule**.
2. **Condition** → pick the platform metric (e.g. *DTU percentage*, *CPU Percentage*, *Dead-lettered messages*), set operator / threshold / window.
3. **Actions** → default action group. Name + severity → **Create**.

> Write the threshold you chose next to each rule (or in the rule description) so whoever inherits the system can tune it.

## Alert Rules

To create alerts for the other rules, here are the triggers you need to create. Except where noted, all are based on the "Custom log search" signal in Application Insights and fire when the result count crosses the threshold shown.

### Data-flow alerts

These alerts cover enabled imports. A cycle's **pause** defaults to 10 minutes (20 at Gentle), but the work before it can take much longer; “10-minute pause” is not a promise of a completed cycle every ten minutes. Disable workload-specific rules when that import is intentionally off.

* **Activity import cycle has stalled** (no end-of-cycle log)

App Insights Query | Time Period | Trigger count
-|-|-
`traces \| where operation_Name == "Office365ActivityImporter" and message startswith "Finished activity import"` | 24 hours (1440 minutes) | 0

This is the message logged at the very end of an activity-import cycle (`ProgramTasks.DownloadActivityData` in `WebJob.Office365ActivityImporter`). The line also carries the run-time and the `ImportStat` summary, so a missing one for 24h indicates the importer has died, is crash-looping, or is blocked on a long Activity API page.

* **No audit events received from the Activity API**

App Insights Query | Time Period | Trigger count
-|-|-
`traces \| where operation_Name == "Office365ActivityImporter" and message startswith "Audit events import: Got"` | 6 hours (360 minutes) | 0

This trace is emitted by `ActivityImporter` once per cycle and includes the number of audit events returned from the Office 365 Management Activity API (`"Audit events import: Got {N} audit events from {M} summary reports..."`). A long gap means either the Activity API is failing for this tenant (auth/permissions/tenant-side outage) or the importer is no longer reaching the audit phase — both warrant immediate investigation. The 6-hour window is short enough to catch a real outage but long enough to ride out a slow import or transient Graph 5xx.

* **User metadata import has stopped completing**

App Insights Query | Time Period | Trigger count
-|-|-
`traces \| where operation_Name == "Office365ActivityImporter" and message startswith "User import - complete"` | 24 hours (1440 minutes) | 0

This trace is the final line of `UserMetadataUpdater.RunUpdate` (`"User import - complete. Inserted {N} new users, updated metadata for {N} existing users..."`). If it doesn't appear in a 24-hour window, the Graph user import is either disabled, throwing repeatedly, or running but never finishing (e.g. throttled by Graph). Two common false-positive cases to be aware of:

  * The trace `"Skipping user metadata import"` is emitted when the user import is intentionally turned off in configuration — if you've disabled it, also disable this alert.
  * If user import permissions are missing, the parent step logs `"ERROR: Can't access Teams user data - are application permissions configured correctly?"` and the cycle returns early. Pair this rule with the next one to distinguish the two scenarios.

* **Graph/Teams import is being skipped because of permissions**

App Insights Query | Time Period | Trigger count
-|-|-
`traces \| where message startswith "ERROR: Can't access Teams user data"` | 1 hour | > 0

Fires when the Graph application permissions have been revoked or the app secret/certificate has gone stale. The web-job swallows the 403 from Microsoft Graph and logs this warning instead of crashing, so without an alert the user metadata and Teams import will silently stop refreshing.

* **Issues writing data into SQL**

App Insights Query | Time Period | Trigger count
-|-|-
`exceptions \| where outerMessage contains "because the database is read-only"` | 10 minutes | > 2
`exceptions \| where outerType == "System.Data.SqlClient.SqlException"` | 1 hour | > 10

The first query surfaces "database full" situations on Azure SQL (the server forces the database into read-only when it reaches its max size). The second one catches persistent SQL errors of any kind. The web-jobs use `System.Data.SqlClient`, so `outerType` is the correct match — if you ever migrate the project to `Microsoft.Data.SqlClient`, update the rule to match.

### Infrastructure load alerts

* **App Service Plan**

For this, you need to add an alert to the App Service Plan that hosts the web app and web-jobs (not on an individual App Service).


It's normal to have high CPU during an import cycle, so set this trigger value high (e.g. > 90% average) for a fairly long period (e.g. 1 hour) to avoid noise.

* **SQL Database**

Create the alert on the database & select **DTU percentage** for the signal (not DTUs used). DTUs are a simplified measure of CPU, memory, and disk I/O all together. If the database is consistently at 100% then you need to scale up the number of DTUs available.


DTUs explained — [Service tiers - DTU-based purchase model - Azure SQL Database | Microsoft Docs](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tiers-dtu).


* **Service Bus** (only if the Teams calls import is enabled)

Service Bus may need scaling if the number of Teams calls to be tracked is very high. Alert on the **Throttled Requests** metric (should stay at 0) and **Server Errors** (also 0). If you start to see throttling, scale the namespace up.

### Permissions alerts

* **Entra ID (AAD) app-secret expiration**

App Insights Query | Time Period | Trigger count
-|-|-
`exceptions \| where innermostMessage contains "Invalid client secret is provided"` | 10 minutes | > 2

This catches the standard AAD/MSAL error (AADSTS7000215) raised when the configured app secret has expired or been rotated. Rotate the secret in Entra ID and update the configuration in Key Vault / App Service settings to clear it.

### Health-telemetry alerts (component health, heartbeat, credential expiry, exception spike)

Verify which events/components your installed build actually emits before relying on these rules. A Service health HTTP check is not proof that a matching background `HealthCheck`/`ImporterHeartbeat` event exists. Until periodic heartbeats are present, use **FinishedImportCycle over a generous window**, such as 24 hours; a 30-minute no-cycle rule can false-alarm during legitimate long work.

* **Any component reported unhealthy**

App Insights Query | Time Period | Trigger count
-|-|-
`customEvents \| where name == "HealthCheck" and tostring(customDimensions.Status) == "Unhealthy"` | 15 minutes | > 0

One generic rule covers SQL, Activity API, Graph, Key Vault, Service Bus, the runtime credential, DNS and the audit-import blob checkpoint (`BlobCheckpoint`, which also reflects whether the storage account's Table service is reachable) — the `Component` dimension tells you which one failed. Append `and tostring(customDimensions.Component) == "Sql"` to alert on a single component only. The [Copilot audit backfill](Copilot#when-a-backfill-finishes) reports as `CopilotAuditBackfill` too, but only ever as `Healthy` or `Degraded`, so this rule never fires for it; follow a backfill on its own page instead.

Message tracing reports as `MessageTracing`: `Degraded` for as long as it's switched on, as a reminder, or when it was requested but can't run or can't save to storage, and `Healthy` once it's off. It's never `Unhealthy`, so this rule doesn't fire for it. See [Troubleshooting → Message tracing](Troubleshooting#message-tracing).

* **Web-jobs not heartbeating** (alert when the result is 0)

App Insights Query | Time Period | Trigger count
-|-|-
`customEvents \| where name in ("ImporterHeartbeat", "FinishedImportCycle") and operation_Name == "Office365ActivityImporter" \| summarize beats = count() \| where beats > 0` | 30 minutes **only when periodic heartbeats exist**; otherwise use 24h cycle liveness | 0

Create a second rule with `operation_Name == "AppInsightsImporter"`: combining both jobs can hide one stopped job behind the other's activity.

The final **`where beats > 0` is required for a row-count alert**. `summarize count()` without grouping always returns one row—even when its value is zero—so the earlier query could never meet **Number of results = 0**. Do not remove that filter unless configuring the alert to measure the numeric `beats` column instead.

* **Runtime credential expiring soon**

App Insights Query | Time Period | Trigger count
-|-|-
`customEvents \| where name == "HealthCheck" and tostring(customDimensions.Component) == "Credential" \| extend days = toint(customDimensions.DaysToExpiry) \| where days < 14` | 1 hour | > 0

Proactively warns *before* the app secret / certificate expires and imports start failing with auth errors (which the permissions alert above only catches *after* the fact). Add a second, higher-severity rule at `days < 3` for a "critical" warning.

* **Exception spike (general health probe)**

App Insights Query | Time Period | Trigger count
-|-|-
`exceptions \| summarize errors = count() \| where errors > 10` | 1 hour | > 0

A cheap catch-all. **10 is a synthetic example threshold**: replace it with a value above your own normal hourly baseline. This query returns a row only when that threshold is crossed, so the row-count trigger is **> 0**, not the exception total. Alternatively measure the numeric `errors` column explicitly. Test both a below-threshold and an above-threshold case before relying on the rule.

### Upcoming optional-service checks

For opted-in services, inspect **Service health**, the billing connection page, prompt-category run counters and the Agent 365 report's last completed/failed snapshot. Treat **disabled**, **connection required**, **not classified**, **failed**, **usage not reported** and **measured zero** as different states. Do not manufacture a generic `HealthCheck` alert for a component that your build has not emitted.

Useful deep diagnostics: [Unknown licence coverage](Licence%20Activity#diagnosing-an-entire-service-shown-as-unknown), [Copilot Adoption lifecycle](Copilot%20Adoption%20Tool#9-monitoring-and-telemetry) and [billing connection remedies](Agent%20Costs#connection-setup-troubleshooting).

> The original guidance also listed alerts for the standalone Yammer importer. Yammer is now imported through the standard Microsoft 365 admin-report APIs by the Microsoft 365 Activity Importer, so the dedicated Yammer alerts are no longer applicable. Yammer auth issues will surface in the generic `SqlException` / activity-import alerts above.
