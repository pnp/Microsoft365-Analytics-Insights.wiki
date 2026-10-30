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
## What good looks like

Your deployment is healthy when **all** of these are true:

- [ ] You can sign in to the web portal, and **Administration → Service health** loads for someone holding `Portal.Administration`.
- [ ] `Portal.Administration` and `Portal.SeePII` are assigned only to the people who need them, and the `EnforcePortalRoles` app setting is absent or `true`.
- [ ] Sign-in assignments match the authorised report/operations audiences, including aggregate-only readers where intended.
- [ ] Both web-jobs — **AppInsightsImporter** and **Office365ActivityImporter** — show **Running** in the App Service *web-jobs* blade. (Without SharePoint page tracking, AppInsightsImporter runs but waits idle.)
- [ ] Each web-job prints its configured values at start-up with no authentication or connection errors.
- [ ] Enabled workloads produce expected SQL facts after their delivery lag; missing coverage/failed imports are not mistaken for zero activity.
- [ ] The Office 365 activity importer completes a full import cycle at least once every 24 hours (see [Monitoring](Monitoring)).

If any check fails, start with [Troubleshooting](Troubleshooting) and [Known issues](Known%20Issues).

<a id="upcoming-optional-feature-verification"></a>
### Optional-feature verification

Check only the features you switched on.

- [ ] The database has every migration up to the release you installed: for Stable 1856 and 1857 that is `202610230900001_AddCopilotCostPreview`, and the saved installer configuration is **3.5.0**. Don't record standalone repair scripts as migrations.
- [ ] An Administration-only account cannot bypass a global filter; both independent roles are needed. Named lists/exports remain hidden without See PII.
- [ ] Billing consumption shows a successful connected-administrator import, or an explicit **connection required/reconnect/failure** state; capacity is not a Cowork bill.
- [ ] Prompt opt-in is durable and explicitly approved. Review classified/capped/failed counts and version; confirm the report is reachable with history enabled even if audit is off. Ten-person suppression and model-accuracy caveats are understood.
- [ ] Leadership reads are completed by the importer, use current direct membership and suppress both small cohorts/complements for every reader.
- [ ] Agent 365 shows a dated completed catalog or an explicit failed/not-reported state; missing metrics are not zero or billed usage.
- [ ] The adoption editor loads the expected version and 33 fields; historical/present comparisons use the same effective rules. There is no operational activation-window setting.
- [ ] With both roles, one-person diagnostics distinguish stored/current/history evidence. A queued refresh's observed outcome—not a synthetic screenshot—establishes whether it was applied.
- [ ] If monitoring is opted in, the provisioning step succeeded, scopes match the actual hosting plan, and notification delivery is separately accepted. Client-secret expiry remains unknown to the active credential probe.
- [ ] Optional backfill remains **Preview**, with gaps/cancellation/quota/recovery warnings disclosed. Optional historical repair and model evaluation have their own approvals and acceptance evidence.

Keep deployment evidence private and synthetic examples in public reports. These checks are an operator acceptance checklist, **not a claim that this audit deployed or queried your services**.
