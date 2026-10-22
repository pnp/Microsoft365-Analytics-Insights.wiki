[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Diagnostic Queries**

### Queries an operator actually wants

**One row per run — start here, and find your `RunId`:**

```kusto
customEvents
| where timestamp > ago(1d) and name == "CopilotAdoptionLifecycle"
| extend RunId = tostring(customDimensions.RunId), Stage = tostring(customDimensions.Stage),
         WindowDays = toint(customDimensions.WindowDays), ElapsedMs = tolong(customMeasurements.ElapsedMs)
| summarize Started = min(timestamp), LastEvent = max(timestamp), MaxElapsedMs = max(ElapsedMs),
            Stages = make_set(Stage, 64), FailedQueries = countif(Stage == "QueryFailed"),
            FailedSteps = countif(Stage == "StepFailed"), Heartbeats = countif(Stage == "Heartbeat")
            by RunId, WindowDays, InstanceId = tostring(customDimensions.InstanceId)
| join kind=leftouter (
    customEvents
    | where timestamp > ago(1d) and name == "CopilotAdoptionAnalysis"
    | project RunId = operation_Id, FiguresIncomplete = tostring(customDimensions.FiguresIncomplete)
  ) on RunId
| extend Published = set_has_element(Stages, "ServiceReturned") or set_has_element(Stages, "CachePublished")
| extend Outcome = case(
    set_has_element(Stages, "Failed"), "Failed (exception)",
    set_has_element(Stages, "GateTimedOut"), "Dropped: no slot within the queue wait",
    set_has_element(Stages, "QueueFull"), "Turned away: queue full",
    set_has_element(Stages, "Abandoned"), "Abandoned before it touched the database",
    Published and (FailedQueries > 0 or FailedSteps > 0), "Completed - DEGRADED",
    Published and FiguresIncomplete == "true", "Completed - figures incomplete",
    set_has_element(Stages, "CompletionTelemetryReturned"), "Completed",
    Published, "Completed (completion event not confirmed)",
    set_has_element(Stages, "HostStopping"), "Interrupted (host stopping)",
    LastEvent < ago(2m), "Stopped with no terminal event (process lost?)",
    MaxElapsedMs > 600000, "Still running after 10+ min (the page has given up)",
    "Running")
| project Started, RunId, WindowDays, Outcome, TotalSec = round(MaxElapsedMs / 1000.0, 1),
          FailedQueries, FailedSteps, Heartbeats, InstanceId, LastEvent
| order by Started desc
```

"Completed" means the run finished without a failed query or step, which is not the same as complete figures: they can also be incomplete while the Copilot interaction backfill is catching up. In Stable 1852 the query picks that up from the completion event's `FiguresIncomplete`; on 1838, which does not send it, check the page's banner or `figuresIncomplete` in the summary JSON.

`CachePublished` is the moment the page could show the result. The cache is written just before `ServiceReturned` is sent, so either of the two means the result was available; the query treats them alike. `CompletionTelemetryReturned` only confirms the completion event was handed to the channel afterwards. A run with the first and not the second, long after it finished, produced its result, but its `CopilotAdoptionAnalysis` event is unconfirmed — look for one with the same `operation_Id`, since the event can arrive when its confirmation does not. A `StepFailed` with no `QueryFailed` is still a degraded run: the step's own C# code (a projection, or the scoring) failed after its queries had returned.

**Everything one run did, in order:**

```kusto
customEvents
| where timestamp > ago(3d) and name == "CopilotAdoptionLifecycle"
| where tostring(customDimensions.RunId) == "<RunId>"
| project timestamp, Seq = tolong(customMeasurements.Sequence), Stage = tostring(customDimensions.Stage),
          Step = tostring(customDimensions.Step), Query = tostring(customDimensions.Query),
          ExceptionType = tostring(customDimensions.ExceptionType), FailureKind = tostring(customDimensions.FailureKind),
          SqlErrorNumber = tostring(customDimensions.SqlErrorNumber), DurationMs = tolong(customMeasurements.DurationMs),
          ElapsedMs = tolong(customMeasurements.ElapsedMs), Active = tostring(customDimensions.ActiveOperations),
          WorkingSetMB = round(todouble(customMeasurements.ProcessWorkingSetBytes) / 1048576, 0),
          Shutdown = tostring(customDimensions.ShutdownReason)
| order by Seq asc
```

**Which queries fail or are close to the timeout?** Seven days, for trends and for picking the slow ones:

```kusto
customEvents
| where timestamp > ago(7d) and name == "CopilotAdoptionLifecycle"
| extend Stage = tostring(customDimensions.Stage)
| where Stage in ("QueryCompleted", "QueryFailed")
| extend Query = tostring(customDimensions.Query), WindowDays = toint(customDimensions.WindowDays),
         ExceptionType = tostring(customDimensions.ExceptionType), FailureKind = tostring(customDimensions.FailureKind),
         DurationMs = tolong(customMeasurements.DurationMs)
| extend Failure = case(Stage == "QueryCompleted", "",
    isnotempty(FailureKind), FailureKind,
    ExceptionType == "Win32Exception" and DurationMs >= 85000, "Timeout (inferred)",
    ExceptionType)
| summarize Runs = count(), Failures = countif(Stage == "QueryFailed"),
            p50 = percentile(DurationMs, 50), p95 = percentile(DurationMs, 95), MaxMs = max(DurationMs),
            FailureKinds = make_set_if(Failure, Stage == "QueryFailed", 8)
            by Query, WindowDays
| order by Failures desc, p95 desc
```

**Why was SQL slow?** The telemetry says *which* query took the time and how it failed, not what the database was waiting on. For that, take the failing query's UTC window to the Azure SQL database itself: Query Store (Query Performance Insight in the portal) for the top queries by duration and CPU in that window, their wait categories (`sys.query_store_wait_stats`), and the database's CPU, Data IO, Log IO and DTU metrics. A query that is slow only while the importer is running points at contention rather than at the query.

**How slow is the analysis, and which step owns it?**

```kusto
customEvents
| where name == "CopilotAdoptionAnalysis"
| summarize p50 = percentile(todouble(customMeasurements.TotalMs), 50),
            p95 = percentile(todouble(customMeasurements.TotalMs), 95),
            runs = count()
        by window = tostring(customDimensions.WindowDays)
```

```kusto
customEvents
| where timestamp > ago(7d) and name == "CopilotAdoptionAnalysis"
| mv-expand kind=array m = customMeasurements
| extend Step = tostring(m[0]), Ms = todouble(m[1])
| where Step endswith "Ms" and Step != "TotalMs"
| summarize p50 = percentile(Ms, 50), p95 = percentile(Ms, 95), MaxMs = max(Ms) by Step
| order by p95 desc
```

**Were several periods analysed at once?** Overlapping runs compete for the same database.

```kusto
customEvents
| where timestamp > ago(1d) and name == "CopilotAdoptionLifecycle"
| summarize Start = min(timestamp), End = max(timestamp), WindowDays = take_any(toint(customDimensions.WindowDays))
            by RunId = tostring(customDimensions.RunId)
| mv-expand Minute = range(bin(Start, 1m), bin(End, 1m), 1m) to typeof(datetime)
| summarize ConcurrentRuns = dcount(RunId), Windows = make_set(WindowDays) by Minute
| where ConcurrentRuns > 1
| order by Minute desc
```

**Web-process memory during analyses** (each cached analysis holds tens of thousands of rows per list):

```kusto
customEvents
| where timestamp > ago(7d) and name == "CopilotAdoptionLifecycle"
| where isnotnull(customMeasurements.ProcessWorkingSetBytes)
| summarize WorkingSetMB = max(todouble(customMeasurements.ProcessWorkingSetBytes)) / 1048576
            by bin(timestamp, 10m), cloud_RoleInstance
| render timechart
```

Suggested alerts. The [Health Alerts](Health%20Alerts) procedure alerts on the **number of rows** a query returns, so each query below returns rows only when there is something to act on:

- **any `QueryFailed` in 24 hours**:

  ```kusto
  customEvents
  | where timestamp > ago(24h) and name == "CopilotAdoptionLifecycle"
  | where tostring(customDimensions.Stage) == "QueryFailed"
  | summarize Failures = count(), Queries = make_set(tostring(customDimensions.Query), 16)
  | where Failures > 0
  ```

  The last line matters: a `summarize` with no `by` returns a row even when nothing matched, which would fire the alert every time;
- **a run with no terminal event after 15 minutes** — stuck, very slow, or lost with its process:

  ```kusto
  customEvents
  | where timestamp > ago(1h) and name == "CopilotAdoptionLifecycle"
  | summarize Started = min(timestamp), Stages = make_set(tostring(customDimensions.Stage), 64)
              by RunId = tostring(customDimensions.RunId)
  | where Started < ago(15m)
  | where array_length(set_intersect(Stages, dynamic(["ServiceReturned", "CachePublished", "Failed", "HostStopping",
                                                      "Abandoned", "GateTimedOut", "QueueFull"]))) == 0
  ```

- a warning-level rule on **`p95(TotalMs)` above 60 seconds** for any window:

  ```kusto
  customEvents
  | where timestamp > ago(24h) and name == "CopilotAdoptionAnalysis"
  | summarize p95Ms = percentile(todouble(customMeasurements.TotalMs), 95), Runs = count()
              by WindowDays = tostring(customDimensions.WindowDays)
  | where p95Ms > 60000
  ```

They sit alongside the rules on the [Health Alerts](Health%20Alerts) page. Note that page's caveat: `ImporterHeartbeat`, and the `HealthCheck` probes most of its rules look for, come from a later runtime phase (today only the blob checkpoint reports a `HealthCheck`), so until then its liveness rule relies on `FinishedImportCycle`.

> **Asking a customer for evidence?** The lifecycle events are privacy-safe by design and can be shared as they are. Exception *messages* (`innermostMessage`, and the `message` of traces) can quote data values. Ask for exception *types* only, or have the customer review them before sending.

### Exceptions

Workbook generation failures are tracked as App Insights *exceptions* (`TrackException`) plus an error trace, because a failure there is a defect in this application rather than anything the caller did. The endpoint deliberately returns a plain message instead of the exception text — the default Web API behaviour would put the stack trace in a response body reachable by every admin user.

Telemetry never changes request behaviour: every tracking call in this feature is wrapped so that a logging failure cannot turn a working request into a broken one, or replace a useful error with a confusing one.

---

## Related pages

**The Copilot section**

- [Copilot analytics](Copilot) — what Copilot data is collected and when
- [Copilot Adoption – User Guide](Copilot%20Adoption%20User%20Guide) — the practical how-to for this tool
- [Agent costs](Agent%20Costs) — Copilot Studio credits and Azure spend per agent

**Elsewhere**

- [Activity & Usage Analytics](Analytics)
- [Analytics data model](Analytics%20-%20Data%20model)
- [Configuration reference](Configuration%20Reference)

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Telemetry](Copilot%20Adoption%20Telemetry)
