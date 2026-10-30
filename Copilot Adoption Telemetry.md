[Copilot Adoption Tool](Copilot%20Adoption%20Tool) → **Copilot Adoption Telemetry**

## 9. Monitoring and telemetry

The analysis is the most expensive thing the web application does, and its failure mode is quiet: a query that exceeds the 90-second command timeout **degrades to a warning on the page rather than an error**, so a tenant can sit with a half-populated report for months and never raise a ticket. Telemetry exists to make that visible to an operator instead of only to whoever happens to open the page.

It is sent to the solution's own Application Insights resource (the web app's `AppInsightsConnectionString` setting). The web app sends **custom events, traces and exceptions only** — it does not install the Application Insights HTTP modules, so there is no `requests` or `dependencies` telemetry to look for. There are two custom events:

| Event | When | Use it for |
|---|---|---|
| **`CopilotAdoptionLifecycle`** | Many per run, as each boundary is crossed, plus a heartbeat every 30 seconds | Diagnosing a run that is slow, stuck, failing or was killed. **This is the one to start with**: it exists while the run is still going and survives a run that never finishes |
| **`CopilotAdoptionAnalysis`** | One per **completed** run | Trends, percentiles and alerts across runs. It is *not* emitted by a run that hangs, crashes or is recycled |

The lifecycle events carry the run's `RunId` as a dimension. Every event of the run, and any exception it raised, also has it as `operation_Id` — and that is the **only** place the completion event carries it, so join `CopilotAdoptionAnalysis` on `operation_Id`. In Stable 1852 the id is also returned to the browser — `runId` in the 202 "still building" body, an `X-CopilotAdoption-RunId` header, and `diagnostics.runId` in the summary JSON — so a customer's browser trace (HAR) identifies the exact run. Nothing in either event is derived from tenant data: every value is a duration, a count, a compile-time name, a type name or a numeric error code.

### The lifecycle stream

| `Stage` | Meaning |
|---|---|
| `Started` | A run began for `WindowDays` (and a licence override if `HasSeatOverride`) |
| `Queued` / `GateAcquired` / `GateBypassed` *(available in 1852)* | Each web app instance runs at most two analyses at once, plus one more on the overflow slot after a 3-minute wait. The limit is held in the web app's own memory, so a scaled-out plan has that allowance per instance, and while the app restarts with overlapping recycling, the outgoing and incoming copies can briefly each run their own. `Queued` means this run waited for a slot; `GateAcquired.DurationMs` is how long. Heartbeats continue while it waits, with nothing in `ActiveOperations`. `GateBypassed` means this run did not get a slot within 3 minutes and went ahead on the single overflow slot. On its own that does not prove anything is hung — earlier queued runs may simply have taken each slot as it freed — so check whether the runs holding the slots are still heartbeating |
| `GateTimedOut` *(available in 1852)* | Terminal. As `GateBypassed`, but the overflow slot was taken too, so the run was dropped without touching the database rather than adding load. The page keeps polling, and its next poll queues a fresh run with a new `RunId` |
| `QueueFull` *(available in 1852)* | Terminal. Both slots were busy and eight runs were already queued, so the run was turned away at once, without queueing. The page's next poll tries again. Seen repeatedly, more distinct periods and licence overrides are being requested at once than the web app will queue |
| `Abandoned` *(available in 1852)* | Terminal. The run queued, and nobody had asked for its result for 60 seconds with no request still waiting on it, so it never touched the database. It can happen while the run is still queued (it re-checks every 15 seconds) or just after it reaches a slot or the overflow slot. Normal when someone clicks through several periods |
| `StepStarted` / `StepCompleted` / `StepFailed` | One analysis step (licensed users, weekly trend, opportunities, Cowork readiness...) |
| `QueryStarted` / `QueryCompleted` / `QueryFailed` | One SQL query inside a step, named in `Query` |
| `ScoringStarted` / `ScoringCompleted` | The in-memory scoring of the loaded rows |
| `ServiceReturned` → `CachePublished` → `CompletionTelemetryReturned` | The analysis finished and callers can already read it (the cache is written before either of the first two is sent) → publication confirmed → the completion event was handed to the channel |
| `Failed` | Terminal. The run threw; an exception with the same `RunId` is in the `exceptions` table |
| `Heartbeat` | Every 30 s while the run is alive, with `ActiveOperations` (what is running right now), working set, managed heap, Gen2 collections, free thread-pool workers and timer drift |
| `HostStopping` | The web app shut down during the run; `ShutdownReason` says why |

**Reading a failed query.** On builds up to and including 1838, `QueryFailed` carries only `ExceptionType`, the *innermost* exception's type. A SQL command timeout's innermost exception is `Win32Exception` (SqlClient wraps "The wait operation timed out" in a `SqlException` with error number -2). So on those builds, read **`ExceptionType = Win32Exception` with `DurationMs` ≈ 90,000 as a command timeout**. `SqlException` covers every other SQL error, and the page's warning text says which. In Stable 1852, failure events also carry:

- **`FailureKind`**, one of:
  - `Timeout`
  - `Deadlock`
  - `Throttled`
  - `Unavailable`
  - `Connection`
  - `Permission`
  - `SchemaMismatch` (the database was not upgraded)
  - `SqlError`
  - `Cancelled`
  - `OutOfMemory`
  - `Other`
- **`SqlErrorNumber`**, for example `-2` for a timeout, `1205` for a deadlock, `208` for an invalid object, or `10928`/`40501` for Azure SQL resource limits.
- **`Win32ErrorCode`**.
- **`ExceptionChain`**: the exception type names, outermost to innermost.

**What the last event of a stuck run tells you:**

| Last evidence | What it proves |
|---|---|
| No `Started` event and an immediate page | A 10-minute web-process cache hit; nothing ran |
| `QueryStarted` without `QueryCompleted` | That query had not returned: connection, SQL execution, transfer and materialisation are all inside this boundary. Query Store says whether SQL itself finished |
| `QueryCompleted` without `StepCompleted` | SQL returned; the C# projection for that step did not finish |
| All steps complete, no `ScoringCompleted` | Final in-memory scoring stalled or failed |
| Repeating `Heartbeat` | The run is alive; read `ActiveOperations` to see what it is waiting on |
| `HostStopping` | A graceful shutdown interrupted the run |
| No terminal event, and the next run has a new `InstanceId` | Abrupt process loss (recycle, out-of-memory, crash) |

**Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)): an analysis whose figures are incomplete (`FiguresIncomplete`, for example because a query timed out) is reused for **one minute**, not ten, so a reload soon after a passing database problem runs the analysis again instead of showing the incomplete figures for ten minutes. A complete analysis is still reused for ten minutes.

### The completion event

Every completed analysis also emits one **`CopilotAdoptionAnalysis`** event, with per-step durations as *measurements* (numbers), not dimensions (strings) — so they can be percentiled and charted without casting.

| Where | What |
|---|---|
| `customDimensions` | `WindowDays`, `WarningCount`, `Outcome` (`Complete` / `Degraded`), `TimedOut`, `SlowestStep`; Stable 1852 also includes `FiguresIncomplete` and `FailedSteps` |
| `customMeasurements` | `TotalMs`, plus `<Step>Ms` for every completed step, including `SeatHolderTimeSavedMs` (§3.6). Failure counters include `FailedQueryCount`, `TimedOutQueryCount` and `IncompleteReasonCount`; the tenant-prompt step in 1852 adds `MicrosoftReportFiguresMs`. Use the emitted step names rather than assuming a fixed list of measurements. |

> ⚠️ **Do not alert on `Outcome == "Degraded"` on builds up to and including 1838.** There it means `WarningCount > 0`, and almost every real tenant has at least one caveat that is not a failure — the Cowork eligibility note is added on every run that sees any Cowork use. In Stable 1852 `Outcome` is `Degraded` only when the figures are known to be incomplete (`FiguresIncomplete`: a query failed, or data is still being backfilled) or a query or step failed. `TimedOut` changes the same way: from meaning "some step took 90 s or more" to meaning "a query was classified as a timeout". On older builds, use the `QueryFailed` query below instead.

Step names come from `CopilotAdoptionSteps` and query names from `CopilotAdoptionQueries`, so a saved query or alert keeps working across releases.

---

[Return to Copilot Adoption Tool](Copilot%20Adoption%20Tool) · [All topics in this guide](Copilot%20Adoption%20Tool#guide-topics)

[Previous: Copilot Adoption Demo Data](Copilot%20Adoption%20Demo%20Data) · [Next: Copilot Adoption Diagnostic Queries](Copilot%20Adoption%20Diagnostic%20Queries)
