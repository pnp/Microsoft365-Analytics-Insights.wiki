The installer's **Hosting & services > Application Insights & Log Analytics** section can provision Azure Monitor health alerts and an email action group. This is an optional operational safety net, not proof that reports contain fresh data.

> **Shipped in Stable 1854.** Existing saved configurations without `HealthMonitoring` remain opted out; new wizard configurations require a notification email or explicit opt-out. Synthetic workspace screenshots show the controls, not live alert firing or delivered email.

![Hosting and services health-monitoring configuration with a synthetic notification address](media/screenshots/installer-health-monitoring.png)

For additional, manually configured data-flow alerts, see [Health Alerts](Health%20Alerts). For investigation and telemetry queries, see [Monitoring](Monitoring) and [Monitoring system performance](Monitoring%20System%20Performance).

## What does "Alert after no heartbeat (minutes)" mean?

**Yes: if an expected importer sends no heartbeat for X minutes, its Azure Monitor health rule can fire and notify the configured email address.**

The default is **15 minutes**; valid values are **15-1440 minutes**. Each expected importer is checked separately:

| Importer | Purpose |
|---|---|
| `Office365ActivityImporter` | Microsoft 365 imports selected in the installer |
| `AppInsightsImporter` | Web-tracker traffic imports |

An importer normally emits an `ImporterHeartbeat` event at startup and every minute, independently of the import cycle. Completing a cycle also emits a heartbeat. A long-running import should therefore keep heartbeating.

With a value of **15**, the rule looks for that importer's heartbeat in the last 15 minutes. If none is present, the rule reports a missing-heartbeat signal, including when the importer has never emitted one. A working importer does not hide a missing heartbeat from the other expected importer.

**This is not an import timeout, polling interval, or data-freshness threshold.** Changing it does not change the separate 24-hour cycle-completion check or any other alert window.

Azure evaluates the rules **every five minutes**. Allow for that evaluation cadence, telemetry ingestion latency and email delivery: an alert is not guaranteed to arrive exactly X minutes after the last heartbeat. This setting is also not a request to send another email every X minutes.

## What the installer monitors

The installer creates an email action group and **up to seven severity-2 alert rules**, depending on the configured import workloads.

| Rule or signal | Trigger |
|---|---|
| Per-importer liveness | No heartbeat within the configured number of minutes |
| Per-importer cycle completion | The latest completed cycle is more than 24 hours old; or a process has run for more than 24 hours without completing its first cycle |
| Active SQL and credential checks | Latest reported check is unhealthy, or expected SQL/credential health-check telemetry is absent for 30 minutes |
| Certificate expiry | Reported runtime certificate expiry is less than 14 days away |
| Persistent logged SQL failures | More than 10 SQL exceptions within one hour |
| Logged SQL capacity/read-only failures | More than 2 matching exceptions within 10 minutes |
| Logged Teams permissions failure | A matching access-denied trace within one hour |
| SQL CPU | Average CPU above 90% over one hour |
| SQL storage | Average storage usage above 90% over 15 minutes |
| App Service plan CPU | Average CPU above 90% over one hour |
| App Service plan memory | Average memory above 90% over one hour |

Several signals share a rule: there are up to two importer-health rules, one logged-failures rule and four capacity rules. The importer-health rules use the latest check per component, rather than treating an old failure followed by recovery as the current status.

Active checks cover SQL connectivity/schema compatibility and acquisition of the runtime authentication token. They do **not** exercise every downstream API permission. Capacity alerts apply to the **shared database or App Service plan**, not just this solution's contribution to their load.

**Since Stable 1857** ([PR #787](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/787)): for the Microsoft 365 Activity importer, the active checks also include the two Copilot cost connections. They report from the saved connection, not from a live call to the cost APIs, and trigger the rule only when **Unhealthy** or when their telemetry is missing for 30 minutes. A source that is switched off, has no connection saved, or has not yet read successfully does not trigger it. The statuses are in [Health alerts](Health%20Alerts#installer-managed-default-health-alerts).

## What monitoring does not prove

- **Heartbeat present:** the process is alive, not necessarily making progress or importing successfully.
- **Cycle completed:** the importer completed a cycle, but may have imported zero records. Check data freshness separately.
- **Token acquired:** the credential works for token acquisition, not necessarily every Graph or Activity API operation.
- **No logged failures:** absence of errors is not proof of healthy permissions or data flow.
- **Client-secret expiry:** the runtime cannot determine its expiry date. Track and rotate it in Entra ID; the certificate-expiry warning must not be interpreted as secret-expiry coverage.
- **No heartbeat received:** the importer may be stopped or crash-looping, but telemetry delivery/configuration can also be at fault.

The service health page in the web portal complements notifications with an at-a-glance view. See [Web Portal](Web%20Portal).

## Configure and verify notifications

1. Enable **Azure Monitor health alerts** in **Hosting & services**.
2. Enter the notification email address and choose the missing-heartbeat threshold. Keep 15 minutes unless your operating requirements justify a longer detection window.
3. Review the operation under **Review & deploy**, then use **Deploy now** only with approval to apply the settings. Editing or saving the configuration alone does not update Azure.
   Confirm the monitoring step succeeded: provisioning is best-effort and an otherwise successful installation does not prove alerts were configured.
4. In Azure Monitor, inspect the created alert rules and their scopes. Importer rules should correspond to the workloads you enabled.
5. Open the installer's notification action group and use **Test** to verify email delivery. Check spam/quarantine filters and any mail-flow restrictions. This verifies the notification route, not every alert condition.
6. Confirm the expected importers are emitting heartbeats into Application Insights and investigate a missing signal before assuming the import itself is broken.

Example query for checking receipt of heartbeat telemetry:

```kusto
customEvents
| where timestamp > ago(30m)
| where name == "ImporterHeartbeat"
| summarize LastHeartbeat=max(timestamp), Heartbeats=count()
    by JobName=tostring(customDimensions.JobName)
```

No row for an expected importer means no matching telemetry was received in this window; it is not a healthy result. Compare the timestamps with the configured threshold and check importer logs and Application Insights configuration.

## Planned shutdowns and opting out

If you intentionally stop the application overnight or during maintenance, missing-heartbeat alerts are expected. Use an **Azure Monitor alert processing rule** to suppress notifications during that period. Suppression is not a repair and does not make the underlying health condition healthy; review unresolved alerts after maintenance.

To opt out entirely, untick **Azure Monitor health alerts**, review the plan and apply it through **Review & deploy → Deploy now**. This disables installer-owned alert rules and active runtime checks, but retains the notification action group and basic telemetry, including heartbeat telemetry. It does not delete unrelated alerts you manage yourself.

Rerunning the installer reconciles its owned rule definitions, recipient and thresholds, overwriting manual changes to those rules. Keep custom policies in separately named operator-managed rules. If you change runtime import toggles directly in Azure, update and rerun the installer configuration too: the rules do not automatically discover those changes.

Increasing the heartbeat threshold is not a substitute for a maintenance schedule: it also delays detection of an unplanned outage, and other checks have independent windows.

## Costs and troubleshooting

Azure Monitor log/metric alerts, Application Insights telemetry and Log Analytics ingestion/retention can incur charges. Review your Azure pricing and retention settings; opting out of these alerts does not stop basic telemetry costs.

When an alert fires, inspect its signal and affected resource first. A missing heartbeat, overdue cycle, SQL/schema error and credential failure are different conditions and need different investigations. For missing email, check the rule's fired/resolved state, action-group association, alert processing rules and recipient mail filtering. For slow imports or database pressure, see [Monitoring system performance](Monitoring%20System%20Performance).
