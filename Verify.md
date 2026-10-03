Once deployed, these steps will ensure everything is correctly configured and healthy. There is a section on troubleshooting common problems at the end.

## Verify & Limit Access to Solution Website

One component installed as part of the solution is the administration website. It’s used to check the basic status of the system and enable deep analytics for Teams if that’s wanted.

Go to the root address of your app service (as seen from the portal):

If the runtime authentication settings are correct, you’ll be able to login to your app-service & see the status website:

![Graphical user interface, text, application, email Description automatically generated](media/verify-verify-limit-access-to-solution-website.png)

Next, **give the right people the portal's permissions**. From Stable build 1846 the **Administration** area needs the `Portal.Administration` app role, and data about individual people needs `Portal.SeePII`. Nobody holds either until you assign them — including you — so assign them now. See [Portal permissions](Portal%20Permissions).

Then, **limit access to this website**.

Depending on your company directory policies, this website may be accessible to anyone with a valid login on the same directory. We recommend you limit access to this site to just specific users that administer the analytics solution.

![Graphical user interface, application Description automatically generated](media/verify-verify-limit-access-to-solution-website-2.png)

Here you can set whether only specifically assigned users should have access to the web application or anyone in the organization. We recommend limiting the access to specific administrators. With **Assignment required?** set to **Yes**, everyone who uses the portal needs an assignment — including people who should only see aggregate insights. See [Portal permissions → Restrict who can sign in](Portal%20Permissions#restrict-who-can-sign-in).

### Verify Import Jobs are Running

We need to verify that data is being imported successfully into the SQL database from the two web-jobs.

1. In the Azure Portal, under the App Service -> "web-jobs" blade you should see two web-jobs "AppInsightsImporter" and "Office365ActivityImport".
    1. They should both say "running".

        ![A screenshot of a computer Description automatically generated](media/verify-verify-import-jobs-are-running.png)

    2. You can click "logs" to open a new tab/window & see the web-job logs to determine any errors.
    3. Both web-jobs print their configured values at start-up, so verify these settings if there are any errors.

The AppInsightsImporter should look something like this on a good start-up:

![A screenshot of a computer Description automatically generated](media/verify-verify-import-jobs-are-running-2.png)

The Office365ActivityImporter job should report something like this if it is working fine:

![A screenshot of a computer Description automatically generated](media/verify-verify-import-jobs-are-running-3.png)

These logs are also available at `C:\home\data\jobs\continuous` on the app service if you want to look at the full log.

For more logging info, please check Application Insights trace logging– see more info at [Monitoring](Monitoring).

## What good looks like

Your deployment is healthy when **all** of these are true:

- [ ] You can sign in to the web portal, and **Administration → Service health** loads for someone holding `Portal.Administration`.
- [ ] `Portal.Administration` and `Portal.SeePII` are assigned only to the people who need them, and the `EnforcePortalRoles` app setting is absent or `true`.
- [ ] Access to the website is limited to named administrators (not the whole directory).
- [ ] Both web-jobs — **AppInsightsImporter** and **Office365ActivityImporter** — show **Running** in the App Service *web-jobs* blade.
- [ ] Each web-job prints its configured values at start-up with no authentication or connection errors.
- [ ] Data is appearing in the SQL database tables (see [Database schema](Database%20Schema)).
- [ ] A full import cycle completes at least once every 24 hours (see [Monitoring](Monitoring)).

If any check fails, start with [Troubleshooting](Troubleshooting) and [Known issues](Known%20Issues).

At this point, the data-processing part of Microsoft 365 Advanced Analytics Engine is setup!
