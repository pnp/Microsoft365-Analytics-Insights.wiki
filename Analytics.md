The Activity & Usage Analytics Power BI reports show how people use the Microsoft 365 services, week by week, from tables that Azure Automation runbooks compile in the analytics database. This page explains what they need and how to deploy them. To decide who should hold a Microsoft 365 Copilot licence, use the portal's [Copilot Adoption](Copilot%20Adoption%20User%20Guide) page instead.

In this section:

* [Description](#description)
* [Dependent Azure resources](#dependent-azure-resources)
* [Reports deployment](#reports-deployment)
* [Data model description and available metrics](Analytics%20-%20Data%20model)

## Description

Using the Microsoft 365 Advanced Analytics database, this feature aims to allow an administrator to create profiles for different types users depending on their usage of the different Microsoft 365 services used.

A new set of tables is created in the database that aggregate the data from the activity tables of the Microsoft 365 Advanced Analytics engine. These tables are then used in a Power BI report that allows to analyze the users' activity.

The web portal reads the same tables: **Insights > Activity analysis** is the portal's version of this report's **Analytics** page (its *Activity Analysis* and *Filter Settings* views), so you can explore the weekly activity without Power BI. It still needs the runbooks below to compile the weeks. See [Activity analysis](Activity%20Analysis).

Authorised report consumers can analyse weekly activity without being tenant administrators. **Per-user aggregation is still personal data**: restrict SQL/Power BI workspace access and configure any required report security. Portal app roles do not protect a separately published Power BI report or direct database access.

## Dependent Azure resources

The resources that automate the weekly aggregation of the data used by the Power BI report are:

* Automation Account: used to run scheduled PowerShell runbooks.
* Runbooks: several runbooks will be created for different tasks:

| Name | Description | Schedule |
| - | - | - |
| Weekly_Update | Aggregates data for the report | Sunday 6pm |
| Database_Maintenance | Keeps SQL indexes and statistics updated | Sunday 1pm and Sunday 11pm |
| Aggregation_Status | Outputs table sizes and row counts. | On-demand (manual) |

These runbooks are PowerShell scripts that execute SQL stored procedures, so all the work is done at the SQL level. Runbooks are only used to schedule their run.

For this extra reporting to work, the automation jobs to compile the data all need to be enabled.

By default, if usage imports are enabled in the installer, the automation resources to compile these statistics are created but not scheduled, so they won’t run. This is due to the extra demand for the SQL Server database that this extra processing requires.

### Where are the PowerShell scripts stored?

In the runbooks themselves. The scripts ship in the selected build's `Office365ActivityImporter.zip`. The installer takes them from there, uploads each one straight into its runbook in the Automation account, and publishes it. It doesn't stage them in a storage account, so the runbooks are created even when the storage account allows no public network access. The scripts contain no installation-specific data: they read which database to use, and how to sign in to it, from the Automation account, as described below.

### How much extra resources are needed?

Historical starting guidance is 50 DTUs for small profiling populations, with more capacity for larger workloads. It is **not a guarantee for a 200,000-user tenant**; measure retained history, compile duration and concurrent imports/reporting before sizing.

The older estimate of about 8 GB per 10,000 users/year is illustrative, not a current universal storage formula. New metrics, zero-valued rows, indexes and source retention change the footprint.

Set **Automation account → Variables → `WeeksToKeep`** (default 52). It sets how many weeks of compiled profiling data are kept, **not** how long raw audit, prompt or billing data is kept. The `Weekly_Update` runbook reads it. Increasing it later doesn't add the older weeks on its own: see [Rebuilding profiling data](Rebuilding%20Profiling%20Data).

### Automation variables

There are some variables in the automation account:

Variable|Type|Value|Description
-|-|-|-
SqlDatabase|String|database|Name of the analytics database
SqlServer|String|contosoanalytics.database.windows.net|Synthetic SQL server example
WeeksToKeep|Integer|52|Retention in weeks of the analytics data. Data is cleaned every week

### Automation credentials

These are the credentials used by the runbooks to access the database.

Name|Username|Password
-|-|-
SQLCredential|*sqladmin (default)*|*SQL password*

That credential is for the **SQL-login path**. Entra-only deployments use the Automation account's managed identity and contained database access; do not create an empty `SQLCredential` that makes the runbook take the SQL-login branch. See [SQL authentication model](SQL%20Entra%20Access#microsoft-entra-id-for-azure-sql). Private deployments need the documented Hybrid Worker/network path.

## Reports deployment

Once the installation of the engine is completed follow these steps to set up the analytics reports:

1. Confirm that there is data available to aggregate.
2. Link runbooks to schedules.
3. Wait for the runbooks to run.
4. Connect and publish the Power BI reports.

### 1. Confirm data availability

Open **Automation account → Runbooks → Aggregation_Status → Start**, wait for completion and inspect **Output**. Confirm the required source `dbo` tables cover the weeks you intend to compile; a row count in some unrelated workload is not that proof.

### 2. Runbook schedules

Schedules are pre-created in the automation account; they just need linking to the right runbooks. See [Link automation account runbooks to schedules](Runbook%20Schedules) for the full walkthrough.

### 3. Wait for runbooks to run

The aggregation runbook `Weekly_Update` will run on the next Sunday. You can start it manually and wait for it to finish.

Azure Automation **cloud jobs** have a three-hour runtime limit; Hybrid Worker behavior differs. For a long rebuild use the [SQL rebuild procedure](Rebuilding%20Profiling%20Data#running-a-long-rebuild), verify trace failures and resume without deleting completed weeks again.

Run again the `Aggregation_Status` runbook. If you see data in the profiling.* tables, you can move forward with the report.


### 4. Connect and publish the reports

There are two report templates in this folder: [Analytics reports](https://github.com/pnp/Microsoft365-Analytics-Insights/tree/main/reports/Usage%20Analytics)

#### 1st report: Data model

File: `Analytics_DataModel.pbit`

This report is intended for creating the tables in the Power BI service. This report is not intended to be consumed directly by end users. The idea is to keep this report unchanged. This way, if the data model changes after an update, the report that users see will not break.

1. Open the report directly from the file explorer. This way, after loading, it's request to fill in the following parameters:

    * Database server URL: `yourserver.database.windows.net`
    * Database name.
    * The `Use Yammer` parameter will filter out some Yammer metrics if not needed. Use `true` or `false` here.

    >If you open the template from Power BI, the parameters dialog will not appear and you'll have to manually change them in the **Transform data** menu.

1. Choose the database's actual authentication mode. SQL-login deployments use a privately configured login; Entra-only deployments need an authorised Entra contained user. Portal See PII does not grant that SQL connection. Do not reassign the server's single Entra administrator just to publish a report.
1. Once authentication is completed, the report will load the data and, if everything goes well, the data will be shown in the report.
1. On the toolbar click Publish. The workspaces to which the user has access will appear in the publishing dialog. Choose the appropriate workspace and publish the report. If the report has already been published before, it will ask for confirmation before overwriting.

Note: If you haven't authenticated before when you open the Power BI Desktop app, it will now ask for authentication. You must sign in with a user who has a Pro license or access to a Premium Power BI workspace.

#### 2nd report: Generic report

File: `Analytics_Report.pbit`

This report template connects live to the data model you've just published in Power BI and the one that should be used by end users.
The information is displayed in the matrix that can be changed dynamically based on the metrics you choose in the metrics selector.

1. When loading the report, Power BI will return an error because you'll not be able to access the development cube. This is expected. Close the error message and the report will be displayed, albeit with errors.
1. In the toolbar click on the **Transform Data** menu and from that menu select **Data Source Configuration**.
1. A new window will appear where there will be a DirectQuery connection against a data model. Select that connection from the list, right-click, and then click Change Source.
1. A new dialog will appear where the data model that we created in the previous point should appear: `Analytics_DataModel`.
1. Once the data loads, the report should display correctly.
1. At this point, we can publish the report to the same workspace as the previous one.

>**Important!** If you want to extend the report to load additional data, create new calculated columns or measures, you should use this report template and not `Analytics_DataModel.pbit`.

## Additional considerations

### Rebuilding the profiling data

Each week is compiled once and never revisited, so weeks compiled from incomplete data — during an outage, or before an upgrade added new metrics such as Copilot — keep their old numbers. To drop and recompile them, see [Rebuilding profiling data](Rebuilding%20Profiling%20Data).

### Audit events

`dbo.org_urls` scopes SharePoint/OneDrive audit locations. Current builds can import Copilot/Power Platform without any site row when those workloads are enabled; an empty scope does not require a placeholder URL.

By default, **no audit feed is crawled** — every import is opt-in. `Audit.SharePoint` is subscribed only when the `ActivityLog` flag is on, and `Audit.General` (which carries Copilot and Power Platform) only when `Copilot` or `ImportPowerPlatform` is on. See [Configuration reference → What to import](Configuration%20Reference#what-to-import--importjobsettings).

For SharePoint collection, add the real intended roots privately with the appropriate `exact_match` setting. Do not insert dummy content merely to unblock another workload. See [manual URL scope](Manual%20Install%20Web%20Tracking%20and%20Config#configure-filtered-urls).
