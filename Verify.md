Use this checklist after installation/upgrade. It proves basic operation for **enabled workloads**, not model accuracy, complete historical coverage or production-scale performance.

## Verify & Limit Access to Solution Website

One component installed as part of the solution is the administration website. It’s used to check the basic status of the system and enable deep analytics for Teams if that’s wanted.

Go to the root address of your app service (as seen from the portal):

If the runtime authentication settings are correct, you’ll be able to login to your app-service & see the status website:


Next, **give the right people the portal's permissions**. From Stable build 1846 the **Administration** area needs the `Portal.Administration` app role, and data about individual people needs `Portal.SeePII`. Nobody holds either until you assign them — including you — so assign them now. See [Portal permissions](Portal%20Permissions).

Then, **limit access to this website**.

Depending on your company directory policies, this website may be accessible to anyone with a valid login on the same directory. We recommend you limit access to this site to just specific users that administer the analytics solution.


Set **Enterprise application → Properties → Assignment required? → Yes** if limiting sign-in. Assign authorised report readers as well as operators; aggregate-only readers can use the documented ignored `Portal.Reader` role. Administration and See PII are separate, not a substitute for sign-in assignment.

### Verify Import Jobs are Running

We need to verify that data is being imported successfully into the SQL database from the two web-jobs.

1. In the App Service **WebJobs** blade, expect **AppInsightsImporter** and **Office365ActivityImporter** as continuous jobs.
    1. They should both say "running".


    2. You can click "logs" to open a new tab/window & see the web-job logs to determine any errors.
    3. Both web-jobs print their configured values at start-up, so verify these settings if there are any errors.

Check startup configuration privately, then verify **FinishedImportCycle** for each job and **FinishedSectionImport** for the enabled sections. Disabled imports may legitimately do no data work; a running process is not a successful import.


These logs are also available at `C:\home\data\jobs\continuous` on the app service if you want to look at the full log.

For more logging info, please check Application Insights trace logging– see more info at [Monitoring](Monitoring).

## What good looks like

Your deployment is healthy when **all** of these are true:

- [ ] You can sign in to the web portal, and **Administration → Service health** loads for someone holding `Portal.Administration`.
- [ ] `Portal.Administration` and `Portal.SeePII` are assigned only to the people who need them, and the `EnforcePortalRoles` app setting is absent or `true`.
- [ ] Sign-in assignments match the authorised report/operations audiences, including aggregate-only readers where intended.
- [ ] Both web-jobs — **AppInsightsImporter** and **Office365ActivityImporter** — show **Running** in the App Service *web-jobs* blade.
- [ ] Each web-job prints its configured values at start-up with no authentication or connection errors.
- [ ] Enabled workloads produce expected SQL facts after their delivery lag; missing coverage/failed imports are not mistaken for zero activity.
- [ ] A full import cycle completes at least once every 24 hours (see [Monitoring](Monitoring)).

If any check fails, start with [Troubleshooting](Troubleshooting) and [Known issues](Known%20Issues).

<a id="upcoming-optional-feature-verification"></a>
### Optional-feature verification

- [ ] The database includes the required historical migrations through `202610080900001_AddPromptCategories`. **1854 adds no new EF migrations from 1852**; saved installer configuration is **3.4.0**. Do not stamp standalone optional repair SQL as a migration.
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
