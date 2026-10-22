This page explains how to link the pre-created schedules in the Automation Account to the analytics runbooks. It is step 2 of [Reports deployment](Analytics#reports-deployment) for [Activity & Usage Analytics](Analytics).

Schedules are pre-created in the automation account; they just need linking to the right runbooks. Link the schedules by going to the Automation account in Azure portal.


## Create schedules for Database Maintenance

Find the runbooks and click on `Database_Maintenance`.


Link the runbook to a schedule – we’ll add this runbook to two schedules, one by one. First one is `activitylog` maintenance, every `Sunday at 1pm`:


Now set the parameter to start. Click "configure parameters and run settings" and enter `activitylog` in the MAINTENANCETYPE parameter box:

Set the runbook input **MAINTENANCETYPE** to `activitylog` exactly, select the intended schedule and confirm the time zone. See [schedule an Azure Automation runbook](https://learn.microsoft.com/en-us/azure/automation/shared-resources/schedules).

Click OK to confirm parameters. Click OK to confirm this schedule.

Now link another schedule for this runbook to create one for weekly DB maintenance:

* Schedule: `Weekly Sunday 11pm`
* Parameters:

  * MAINTENANCETYPE = `weekly`


Click OK to save.

Confirm you see both schedules for the maintenance runbook:

The linked schedules should show the intended `activitylog` and `weekly` parameter values. Check the schedule's **time zone** and next-run time; “Sunday 1pm/11pm” is not automatically your local time. Avoid overlapping maintenance and importer/report peaks.


## Create schedule for Weekly Update

Link a new schedule for the runbook `Weekly_Update`:

* Schedule: `Weekly Sunday 6pm`
* No parameters


Both these jobs should run without errors but should only be run out of peak hours.

After the first scheduled run, inspect **Job output/errors** and **`profiling.TraceLogs`**, then confirm compiled source/target dates. A completed Automation job alone does not prove every profiling week compiled successfully. Private-only SQL requires the documented Hybrid Worker and private connectivity.

## Next step

Continue with [step 3: Wait for runbooks to run](Analytics#3-wait-for-runbooks-to-run).
