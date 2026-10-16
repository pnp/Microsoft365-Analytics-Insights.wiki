# Maintaining the .NET 10 parallel branch

This page is for project maintainers, not an upgrade instruction for deployed installations. The long-lived `net10` branch is a .NET 10 / ASP.NET Core proof of concept that tracks stable `main`. Customer releases continue to use Windows / .NET Framework 4.8 until a separate cutover is approved.

The adopted design is **two single-target branches**, not shared projects multi-targeted to `net48;net10.0`. Framework-neutral improvements go through a pull request to `dev` first, reach `main` in a stable release, and are then carried into `net10`. Only runtime-specific porting belongs exclusively on `net10`.

The data layer currently remains **EF6**. The EF Core V1 baseline is separate work tracked in [issue #528](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/528); completing the framework-port milestone does not claim that baseline is implemented.

## When to sync

Forward-port **every published stable release**, including bug-fix releases. Always merge **`main` into `net10`**, never the reverse. A testing build on `dev` does not require a forward-port.

The [release-manager checklist](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/main/.github/agents/release-manager.agent.md#6-sync-the-net10-poc-branch) includes this as part of finishing a release. Keep port-specific changes out of the customer release pipeline.

## Repeatable sync procedure

Use a dedicated worktree so other sessions and uncommitted changes in the main checkout remain untouched. Commands below run in PowerShell from the repository root. Replace the worktree path and build number with the values for the release being carried across.

1. Refresh the stable and port branches and measure the starting drift:

   ```powershell
   git fetch origin
   git --no-pager rev-list --left-right --count origin/main...origin/net10
   ```

   The first number is the number of stable commits missing from `net10`; the second is the port's own commits.

2. Open the existing dedicated `net10` worktree. If one does not exist, create it once:

   ```powershell
   git worktree add ..\net10-sync net10
   ```

   If there is no local `net10` branch yet, use `git worktree add -b net10 ..\net10-sync origin/net10` instead. Do not create a second checkout of a branch already checked out in another worktree; use that worktree after coordinating with its owner.

3. In that worktree, confirm it is clean, fast-forward to the remote port, and merge stable:

   ```powershell
   Set-Location ..\net10-sync
   git status --short
   git pull --ff-only origin net10
   git merge origin/main -m "Merge stable build <n> (origin/main) into net10"
   ```

   Stop if the worktree is dirty or has unexpected local commits. Resolve conflicts deliberately; a clean textual merge is not proof of equivalent runtime behaviour.

4. Review the merged changes against the runtime differences below. Build and run affected tests locally when hand-resolution was needed. Use explicit file paths when staging conflict resolutions, and include the resolved areas and deliberately omitted Framework-only changes in the release handoff.
5. Push the port and inspect the **actual results**, not only the workflow's overall green status:

   ```powershell
   git push origin net10
   gh run list --repo pnp/Microsoft365-Analytics-Insights --workflow net10.yml --branch net10 --limit 5
   gh run watch <run-id> --repo pnp/Microsoft365-Analytics-Insights --exit-status
   ```

6. Refresh and confirm that no stable commits remain missing:

   ```powershell
   git fetch origin
   git --no-pager rev-list --left-right --count origin/main...origin/net10
   ```

   Require **0 on the left**, successful build and drift jobs, and an understood test result before reporting the forward-port complete. If another stable release landed during the sync, repeat the procedure.

## Runtime differences that need a semantic review

| Area | Required handling |
|---|---|
| Configuration reads | `net10` uses `appsettings.json`, user secrets and environment variables through `AnalyticsConfig.AppSettings`. A newly merged `ConfigurationManager.AppSettings` call can compile but silently read nothing. Search the merged changes for `ConfigurationManager` and port each applicable call. |
| XML configuration | `App.config`, `Web.config`, `*.Template.config`, binding redirects and configuration transforms do not exist on the port. A change only to these files may be deliberately omitted; record why rather than recreating the XML machinery. |
| Project files | Preserve the port's SDK-style targets and resource registrations. Check that newly introduced source and embedded SQL resources are still included. |
| Web application | `main` uses System.Web / MVC 5 / Web API 2; the port uses ASP.NET Core and TestServer-based test hosts. Port routes, permission checks, consent flows and serialization contracts, not just matching lines. |
| SQL and portal | These are normally framework-neutral, but still review schema/resource registration and API contracts. The port must track the stable schema; do not introduce an independent schema change as part of a sync. |

If the merge needs substantial new porting rather than understood conflict resolution, report it as incomplete instead of guessing. Do not merge the port back into `main`.

## CI and drift monitoring

The dedicated [net10 build workflow](https://github.com/pnp/Microsoft365-Analytics-Insights/blob/net10/.github/workflows/net10.yml) builds all 13 ported projects, exercises the demo generator, runs the .NET 10 tests, and checks the demo image. It publishes test-result artifacts, **not customer release packages**.

The workflow runs on relevant port changes and pull requests, can be dispatched manually, and checks drift on Mondays. Its `drift_check` job warns when stable commits are missing and fails above its configured divergence threshold (currently 75 commits). That threshold is an alerting tolerance, **not permission to skip a release sync**: the completion target is always zero behind.

Build and selected invariant tests are hard gates. **The full-suite step reports failures as warnings and uploads its TRX**, so a successful workflow alone is not evidence that every test passed. Read the full-suite totals and inspect any failed results. Environmental failures must be explained, not silently treated as a clean regression run.

Keep this workflow separate from `ci.yml` and `tests.yml`. Adding `net10` matrix legs or triggers to those customer workflows can change required status-check names and interfere with normal `dev` / `main` pull requests.

## Evidence that the process has been exercised

Stable build **1852** was merged into the port as `bce9e14c` (`Merge stable build 1852 (origin/main) into net10`). The associated [net10 run](https://github.com/pnp/Microsoft365-Analytics-Insights/actions/runs/38552741745) completed its build, drift and demo-image jobs successfully; the full suite reported **4,884 passed, 0 failed, 27 skipped**. The branch contained all stable `main` commits at that point.

This proves the parallel-branch build/test and release-sync milestone, not production readiness. Real-tenant web sign-in, deployed WebJob packaging and throughput, installer DPI/config compatibility and the EF Core baseline retain their own acceptance criteria in the corresponding issues.
