Occasionally it’s necessary to update the solution to a new version; either to resolve an issue or to take advantage of new capabilities.

The new version can either be a stable build or a testing build if you need a fix more urgently.

## Installer Upgrade Method

For stable builds, just follow the installation instructions again making sure that the "latest stable" release option is selected in the sources tab:

![Graphical user interface, text, application Description automatically generated](media/updating-the-solution-installer-upgrade-method.png)

For testing/dev builds you need to download each component manually from the releases website, and then in the installer specify each file location:

![Graphical user interface, text, application Description automatically generated](media/updating-the-solution-installer-upgrade-method-2.png)

Make sure you don’t mismatch each file.

Start the installation as before from the same configuration file + the above settings. The process will be as before:

1. Create Azure resources where necessary (if this is an upgrade, it shouldn’t need to create anything new).
2. Update the import web-jobs with the configured versions above.
3. Upgrade the SQL schema with any new changes.
    1. Most new versions don’t introduce schema changes, but some do.
4. Save the configuration applied in the SQL database & enter SharePoint URLs installed to, to the "org_urls" table so activity imports work there too.
5. Restart the app service.

The output should look something like this:

![Text Description automatically generated](media/updating-the-solution-installer-upgrade-method-3.png)

**Important**: once done, verify the web-jobs are running as per the [Verify](Verify#verify-import-jobs-are-running) page. If a database schema change has been applied or is required, then you should double-check the new binaries are running correctly.

## Schema-change considerations

Most upgrades do not change the database schema. When they do, the installer will run any pending Entity Framework migrations during step 3 above. Some migrations can take significant time on large tenants — read the release notes for the version you are upgrading to before starting the maintenance window.

### Audit Events FK upgrade (when upgrading past the release that introduced it)

The release that adds `AddAuditEventsOperationIndex` and `AddAuditEventsOperationFK` repairs a long-missing foreign key on `audit_events.operation_id`. On databases with more than ~50M audit events the FK validation step can take from minutes to hours depending on storage and SQL tier. **Before applying this upgrade on a large database**:

1. Stop the analytics web jobs.
2. Pause / unschedule Power BI dataset refreshes.
3. Consider scaling Azure SQL DB up temporarily for the duration of the upgrade.

See [Audit Events FK Upgrade](Audit%20Events%20FK%20Upgrade) for full timing estimates, the orphan-cleanup behaviour, and pre/post sanity-check scripts.
