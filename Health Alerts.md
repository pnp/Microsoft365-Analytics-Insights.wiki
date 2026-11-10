<a id="guide-topics"></a>
**In this section:** [Health Alert Rules](Health%20Alert%20Rules)

Once everything is running, we highly recommend creating alerts for the system to monitor health & be able to respond to problems, should they happen.

> Health alerts are part of the broader [Monitoring](Monitoring) guidance. For diagnosing *slow* imports and database growth, see [Monitoring system performance](Monitoring%20System%20Performance).

> Prefer a single at-a-glance view first? The web portal has **Administration → Service health**, which answers "is it working?" without opening Azure — it shows import liveness, an exceptions overview, per-component health and data freshness, reading (via `api/Health`) the same App Insights signals these alerts use. Alerts are how you get *told* when something breaks; Service health is the pull/at-a-glance board. See [The web portal](Web%20Portal) for how the portal is laid out.


If something like this happens, you need alerts to warn you before the imports stop working.

We're going to monitor the following metrics & problems:

<a id="installer-managed-default-health-alerts-pending-release"></a>
## Installer-managed default health alerts

For a field-by-field explanation of the installer settings, especially **"Alert after no heartbeat (minutes)"**, see [Installer health monitoring](Installer-health-monitoring).

**Shipped in Stable 1854**, including the hosting-plan targeting fix in #765. These are released controls, not evidence that a particular deployment passed notification acceptance.

The monitoring phase provisions one email action group and **up to seven severity-2 Azure Monitor rules**. It combines independent importer liveness, SQL/schema and credential checks with selected failure/capacity alerts. It is **not proof of successful imports or complete proactive-health coverage**. Monitoring provisioning is best-effort: installation continues if that step fails, but the operator must repair the failure before relying on alerts.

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

**Since Stable 1857** ([PR #787](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/787)): the Microsoft 365 Activity importer also reports two cost-connection checks on the same schedule: `CopilotCostApi` (shown as **Copilot Credits API**) and `CopilotStudioConsumption` (**Copilot Studio consumption API**). They read the saved connection and the outcome of its recent reads; they do not call the cost APIs themselves. A source that is switched off is **Healthy**. One with no connection saved, or no successful read yet, is **Degraded**. One that needs reconnecting, was refused, or whose connection store cannot be read is **Unhealthy**. (Copilot Studio consumption with no `Storage` connection string configured at all counts as not connected, not as unreadable.) A source whose reads are failing is **Degraded** for 15 minutes and **Unhealthy** after that. The managed rule triggers on **Unhealthy**, or on a check missing for over 30 minutes, so a **Degraded** cost check appears on the Health page and as a portal banner but does not trigger it. The Health page leaves a source out while it is switched off or has no connection saved; the App Insights importer reports no cost checks. Banner wording is in [Copilot spend → Connection warnings](Copilot%20Spend#connection-warnings). From the rule's query: it lists all four expected components for the Activity importer, so a rule redeployed against an importer that predates these checks reports them as missing after 30 minutes. Deploy the importer and the rule from the same build. This comes from reading the query; it has not been observed on a live deployment.

After the first content upgrade from an older importer, the rule can fire once (Sev 2) before the new importer has sent these two checks. It should clear once they arrive; investigate only if it persists. An installer run that skips the content update keeps the older pair of required checks, so the two cost checks aren't required until a later run deploys current content.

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

**Cost and operating-hours policy.** Earlier opted-in heartbeat-only feature builds gain the expanded rule set on upgrade. Azure Monitor evaluation, ingestion and retention may bill: two running jobs produce approximately 2,880 periodic heartbeats and 1,728 check events/day (from Stable 1857 the Activity importer runs four checks every five minutes and the App Insights importer two; 1,152 before that), plus cycle-completion pulses/restarts. Up to three log and four metric rules evaluate every five minutes. These bounds are **not a currency cap**; review current pricing and retention policy. For deliberate shutdowns or nightly Always On policy, use an alert processing rule or opt out. Suppression does not prove health.

**Coverage still absent:** no nonzero per-feed freshness guarantee, general exception-spike rule, external web-availability test, independent Service Bus/dead-letter/Key Vault/Storage/DNS probe or complete Graph/Activity permission validation. For dead-lettered Teams calls, add the Service Bus metric alert in [Health alert rules → Infrastructure load alerts](Health%20Alert%20Rules#infrastructure-load-alerts) yourself; [Replaying the Teams calls dead-letter queue](Replaying%20the%20Teams%20calls%20dead-letter%20queue) says what to do when it fires. Quiet or disabled feeds need an explicit freshness policy. Redis is retired and is not reintroduced as a dependency. The separate manual guidance below still matters.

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
