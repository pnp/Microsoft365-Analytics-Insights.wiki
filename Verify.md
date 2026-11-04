Use this checklist after you install or upgrade. It confirms that the solution is running and importing for the **workloads you switched on**. It doesn't prove model accuracy, complete historical coverage or production-scale performance.

## Sign in and limit access to the portal

The web portal is where you check that the service is healthy, and where people read the reports.

1. **Sign in.** Browse to your App Service's root address, for example `https://contoso-analytics.azurewebsites.net/`. You should be sent to the Microsoft sign-in page and then back to the portal. An `AADSTS50011` error means the reply URL isn't registered correctly; see [Runtime app reply URLs](Runtime%20App%20Reply%20URLs).
2. **Give the right people the portal's permissions.** The **Administration** area needs the `Portal.Administration` app role, and data about individual people needs `Portal.SeePII`. Nobody holds either until you assign them, including you. See [Portal permissions](Portal%20Permissions).
3. **Limit who can sign in, if you need to.** Depending on your directory's policies, anyone in your organisation may be able to sign in and see the aggregate figures. To restrict that, set **Enterprise application → Properties → Assignment required?** to **Yes** for the runtime app, and assign everyone who should use the portal: report readers as well as operators. For people who should only see aggregates, create and assign a third role such as `Portal.Reader`, which the portal ignores, so it only lets them sign in. The two portal roles don't replace this sign-in assignment. See [Portal permission verification](Portal%20Permission%20Verification).

<a id="verify-import-jobs-are-running"></a>
## Check the import jobs are running

The solution imports data with two continuous WebJobs on the App Service:

- **Office365ActivityImporter** does almost all the work: Copilot interactions, users and licences, usage reports and every other Microsoft 365 import.
- **AppInsightsImporter** only imports SharePoint page tracking. If **Web sessions** is off, it starts, logs `WARNING: Web-traffic import is disabled in app configuration. Stopping here until the app is restarted.` and then waits idle. That's expected.

To check them:

1. In the Azure portal, open the App Service's **WebJobs** blade. Both jobs should be listed as continuous and **Running**.
2. Select **Logs** for each job. Both print their configured values at start-up, so check those first if you see errors. Keep the log private: it contains your configuration.
3. For each job that has work to do, look for **FinishedImportCycle**, and **FinishedSectionImport** for each enabled section. A running process isn't proof of a successful import, and disabled imports legitimately do nothing.

The full logs are also available at `C:\home\data\jobs\continuous` on the App Service. For Application Insights queries, see [Monitoring](Monitoring).

## Check data is arriving

Open **Administration → Service health** in the portal. Its **Import liveness** tab shows whether the importers are finishing their work, and its **Data overview** tab shows, per workload, approximate row counts and how many rows arrived in the last 24 hours and 7 days. Check the rows for the workloads you switched on. [Getting started → What to expect in the first days](Getting%20Started#what-to-expect-in-the-first-days) explains the timings.

| You switched on | Where to look | Healthy looks like |
|---|---|---|
| Anything | **Import liveness → Last confirmed cycle per job** and **Last run per section** | The Office 365 activity importer finishes a cycle at least once every 24 hours, and the sections you switched on appear with recent runs. |
| **User Entra ID extended metadata** (users and licences) | **Data overview → Users**, then **Insights → Copilot → Copilot Adoption** | Users arrive during the first user import, which takes a while on a large tenant. Once it has finished, Copilot Adoption shows your licensed population. |
| **Copilot interactions** | **Data overview → Copilot interactions**, and **Freshness → Newest audit event** | Rows arrive on the first day, including roughly the week before you installed. After that the newest event is normally 2–3 days old: that is Microsoft's audit delay, not a fault, and you don't have to wait that long before checking the rest. |
| SharePoint audit, Power Platform or DLP | **Data overview → Activity imports (audit events)** | Rows in the last 7 days, with the same audit delay. Power Platform also needs auditing turned on in each environment ([why](Runtime%20Permissions#power-platform-auditing-must-be-turned-on)). |
| Sent email | **Data overview → Sent emails** | Rows in the last 7 days. |
| Teams calls | **Data overview → Teams call records** | Rows after the first calls end. |
| Teams deep analytics | **Data overview → Teams discovered / tracked** | Teams discovered, and the ones you authorised tracked. |
| SharePoint page tracking | **Import liveness → Web tracker**, and **Data overview → Web hits** | Page views in the last 24 hours. *none* means the tracker isn't deployed on the site, or isn't sending to Application Insights. |
| Agent 365 package catalog | **Data overview → Agent 365 package catalog** | *Last successful import:* followed by a date. |

An empty row is not proof of zero activity while an import is failing: check **Last run per section** and the WebJob logs first. Microsoft's usage reports, if you switched them on, are a few days behind too.

## What good looks like

Your deployment is healthy when **all** of these are true:

- [ ] You can sign in to the web portal, and **Administration → Service health** loads for someone holding `Portal.Administration`.
- [ ] `Portal.Administration` and `Portal.SeePII` are assigned only to the people who need them, and the `EnforcePortalRoles` app setting is absent or `true`.
- [ ] Sign-in assignments match the authorised report/operations audiences, including aggregate-only readers where intended.
- [ ] Both web-jobs — **AppInsightsImporter** and **Office365ActivityImporter** — show **Running** in the App Service *web-jobs* blade. (Without SharePoint page tracking, AppInsightsImporter runs but waits idle.)
- [ ] Each web-job prints its configured values at start-up with no authentication or connection errors.
- [ ] Every workload you switched on passes its check in [Check data is arriving](#check-data-is-arriving), allowing for its delivery delay; missing coverage or failed imports are not mistaken for zero activity.
- [ ] The Office 365 activity importer completes a full import cycle at least once every 24 hours (see [Monitoring](Monitoring)).
- [ ] After an upgrade, **Administration → Service configuration → Imports and schema** says **Up to date with this build** (see [Verify the upgrade](Updating%20the%20solution#verify-the-upgrade)).

If any check fails, start with [Troubleshooting](Troubleshooting) and [Known issues](Known%20Issues).

<a id="upcoming-optional-feature-verification"></a>
### Optional-feature verification

Check only the features you switched on. Each feature's page explains where to look.

| Feature | Healthy looks like | Details |
|---|---|---|
| Report filter | Someone with **Administration** but not **See PII** can't bypass a report filter, and named lists and exports stay hidden from anyone without **See PII**. | [Report filter](Report%20Filter), [Portal permission verification](Portal%20Permission%20Verification) |
| Agent costs | The Copilot Studio consumption import shows a successful import through a connected billing administrator, or an explicit *connection required*, *reconnect* or failure state. Capacity figures are not a Cowork bill. | [Agent costs verification](Agent%20Costs%20Verification%20and%20Troubleshooting) |
| Prompt categories | Processing was switched on by a saved administrator opt-in, and the run counters show classified, capped and failed prompts and the taxonomy version. | [Prompt category operations](Prompt%20Category%20Evaluation%20and%20Operations) |
| Leadership comparison | The importer has completed the leadership read from current direct group membership, and small groups are suppressed for every reader. | [Leadership comparison](Copilot%20Adoption%20Leadership%20Comparison) |
| Agent 365 package catalog | A dated completed catalog, or an explicit failed or not-reported state. Missing metrics are not zero, and not billed usage. | [Agent 365 package catalog](Agent%20365%20Package%20Catalog) |
| Copilot Adoption settings | The settings editor loads the expected version. | [Copilot Adoption settings](Copilot%20Adoption%20Settings) |
| Licence diagnostics | With both roles, one-person diagnostics distinguish stored, current and history evidence, and a queued refresh shows its outcome. | [User licence diagnostics](User%20Licence%20Diagnostics) |
| Health alerts | The installer's monitoring step succeeded, the rules' scopes match your hosting plan, and a test notification reached its recipient. Client-secret expiry isn't monitored. | [Installer health monitoring](Installer-health-monitoring) |
| Copilot audit backfill (Preview) | A backfill shows its progress, and any gaps, cancellation or quota warnings. | [Copilot backfill](Copilot%20Backfill) |
| Copilot credit history (preview) | **Check scheduled collection** shows the inventory and the completed, failed and deferred work. | [Copilot credit history](Experimental%20Copilot%20Credit%20Connection) |

Keep real deployment evidence, such as logs, screenshots and exports, private.
