This page explains how to link the pre-created schedules in the Automation Account to the analytics runbooks. It is step 2 of [Reports deployment](Analytics#reports-deployment) for [Activity & Usage Analytics](Analytics).

Schedules are pre-created in the automation account; they just need linking to the right runbooks. Link the schedules by going to the Automation account in Azure portal.


## Create schedules for Database Maintenance

Find the runbooks and click on `Database_Maintenance`.

Link the runbook to a schedule:

* Schedule: `Weekly Sunday 11pm`
* Parameters:

  * MAINTENANCETYPE = `weekly`

Select **Link to schedule**, choose the schedule, then **Configure parameters and run settings**, and enter `weekly` in the **MAINTENANCETYPE** box exactly. Select **OK** to confirm the parameters, and **OK** again to save the link. See [schedule an Azure Automation runbook](https://learn.microsoft.com/en-us/azure/automation/shared-resources/schedules).

`weekly` maintains every index and the statistics of the whole database, including the `*_activity_log` usage tables. The runbook's other mode, `activitylog`, is a legacy run for just those usage tables, kept for older set-ups; it isn't needed, because `weekly` already covers them. If an earlier version of this guide had you link `Database_Maintenance` to `Weekly Sunday 1pm` with `activitylog`, you can unlink that schedule: it repeats, ten hours earlier, part of the index and statistics work that `weekly` does anyway.

The linked schedule should show the `weekly` parameter value. Check the schedule's **time zone** and next-run time; “Sunday 11pm” is not automatically your local time. Avoid overlapping maintenance and importer/report peaks.


## Create schedule for Weekly Update

Link a new schedule for the runbook `Weekly_Update`:

* Schedule: `Weekly Sunday 6pm`
* No parameters


Both these jobs should run without errors but should only be run out of peak hours.

After the first scheduled run, inspect **Job output/errors** and **`profiling.TraceLogs`**, then confirm compiled source/target dates. A completed Automation job alone does not prove every profiling week compiled successfully. Private-only SQL requires the documented Hybrid Worker and private connectivity.

## Next step

Continue with [step 3: Wait for runbooks to run](Analytics#3-wait-for-runbooks-to-run).
