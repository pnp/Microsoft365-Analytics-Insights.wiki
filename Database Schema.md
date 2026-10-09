The result of the analytics imports is a single SQL Server database, which forms the basis for all the insights that can be extracted from the customers’ Microsoft 365 usage.

Use the matching installer's schema upgrade to initialise/update reporting tables and SQL extensions before running new binaries. Some newer objects are raw-SQL **migration-owned**, not EF entities or additions to the legacy `Create DB.sql`.

These are what each table is used for & the data each one contains. No other storage facility is used to store analytics data.

Runtime configuration/checkpoints and delegated credentials are separate from these reporting facts: they live in **`AnalyticsState` Azure Table storage**, not Redis. See [Configuration reference](Configuration%20Reference#runtime-state-in-azure-table-storage). Portal app roles do not restrict direct SQL/Storage access.

> **Upcoming release after Stable build 1850:** catalog, turn-pairing and prompt-taxonomy objects below require the [three additive migration chain](Updating%20the%20solution#exact-migration-and-manual-script-order). No existing-table index build, migration backfill or rewrite is part of that chain.

>**Important**: please only use the direct tables in the database schema, and not any of the views as some of the reports do.

## Time zones

All event and activity timestamps written by the importers are stored in **UTC** (Coordinated Universal Time). No per-tenant time-zone offset is applied during import, so reports should treat every stored time as UTC and convert to a local time zone for display if required. This holds regardless of the source:

- **SharePoint web tracking** – `hits.hit_timestamp`, link clicks and browser sessions are recorded in UTC. The client-side tracker stamps each event with an ISO‑8601 UTC time, and Application Insights also timestamps server-side in UTC; the App Insights importer scans and buckets these by UTC day.
- **Audit-log events** – `audit_events.time_stamp` and all `event_meta_*` tables use the event time reported by the Microsoft 365 Management Activity API, which is UTC. The importer also requests audit content windows in UTC.
- **Usage & activity reports** – the daily `*_activity_log` and weekly usage tables come from the Microsoft Graph reporting APIs, which operate in UTC; each report row is bucketed by UTC calendar day.
- **Teams, calls, sent emails and Copilot events** – Microsoft Graph returns these times in UTC.

## Common/Lookup Tables

These are tables that are shared across both imports/types of data.

| Table Name    | Comments                                                                                                              |
| -| -|
| urls          | Any URL seen in either an audit-log or SharePoint hit. URLs only.                                                     |
| sites         | Site-collections seen by the system. URL base only.                                                                   |
| users         | Users seen by the system. Contains an ID (email address), which can be anonymized if needed, plus the metadata below. |
| webs          | SharePoint web (or sub-web). URL & title. Links to a parent "site".                                                   |
| yammer_groups | Yammer groups. Linked to by yammer_group_activity_log                                                                 |
| license_types | User licenses. Linked to by users.                                                                                    |
| languages     | Spoken languages in Teams channels.                                                                                   |
| keywords      | Keywords of chat in Teams channels.                                                                                   |

## User Metadata

All these tables relate to the users table mentioned above. All are populated from Azure AD metadata.

| Table Name                | Comments                                                        |
| -| -|
| user_company_name         | Lookup table.                                                   |
| user_country_or_region    | Lookup table.                                                   |
| user_departments          | Lookup table.                                                   |
| user_job_titles           | Lookup table.                                                   |
| user_license_type_lookups | Lookup table linking user to a type of license (license_types). |
| user_office_locations     | Lookup table.                                                   |
| user_state_or_province    | Lookup table.                                                   |
| user_usage_locations      | Lookup table.                                                   |

User data is populated for all users on first execution, then only updated users from there onwards when the Graph delta checkpoint is present in the `AnalyticsState` table (`UserImport` / `UserDeltaCode-<tenant-id>-v2`).

### Licence history

The user import also keeps a record of **who held which licence, and when**, and of each licence type's seat counts, every time it completes a licence refresh. Every licence type is recorded, not only Copilot. Copilot Adoption reads `user_license_history` and `license_refresh_runs` to find who held a Copilot seat during a past date range; see [Copilot Adoption Tool → The reporting period](Copilot%20Adoption%20Tool#37-the-reporting-period-rolling-windows-and-past-date-ranges). Nothing else in the portal reads these tables yet, and nothing reads `license_seat_count_history`.

> **Availability:** from the next stable release after build 1846 (migration `202610021200001_LicenceHistory`). History starts at the first licence refresh that completes after the upgrade. Nothing earlier is backfilled.

| Table Name                 | Comments                                                        |
| -| -|
| license_refresh_runs       | One row per licence refresh the user import completes: `completed_utc`, and the refresh before it (`previous_completed_utc`). A refresh that fails part-way records no row. |
| user_license_history       | One row per continuous period in which a user held a licence type (`user_id`, `license_type_id`). `valid_from_utc` is when the import first saw the assignment, and `valid_to_utc` when it saw it gone; `valid_to_utc` is `NULL` while the licence is still held. There is at most one open row per user and licence type. |
| license_seat_count_history | Each licence type's seat counts at every completed refresh, linked to it by `refresh_run_id`: `consumed_units`, and the prepaid `prepaid_enabled_units`, `prepaid_warning_units` and `prepaid_suspended_units`. Not recorded when the import has to read licences user by user (see below). |

**Reading the dates.** The import sees licences only when it refreshes them, so each change is dated by the refresh that noticed it:

- `from_source = 1`: the assignment appeared between two refreshes. It began after `valid_from_previous_refresh_utc` and no later than `valid_from_utc`.
- `from_source = 0`: held **since at least** `valid_from_utc`; the real start isn't known. The first completed refresh after the upgrade records every existing assignment this way, at that refresh's `completed_utc`. Rows opened by drift repair (below) are recorded this way too.
- A closed row ended after `valid_to_previous_refresh_utc` and no later than `valid_to_utc`.

**How the import keeps it consistent:**

- **Drift repair.** Each completed refresh closes any open row whose assignment has gone, and opens a `from_source = 0` row for any current assignment without one. After a completed refresh, the open rows therefore match `user_license_type_lookups`.
- **Renames.** When a licence type's display name changes, its current assignments and their open history move to the renamed licence type, matched by SKU part number. A rename doesn't look like everyone losing one licence and gaining another.
- **The per-user fallback.** When the import can't read the tenant's subscribed SKUs (that needs `Organization.Read.All`), it reads each user's licences one by one. A user whose licence details Graph can't read is skipped for that cycle, rather than having their licences closed. These cycles record no seat counts.
- **Before the database upgrade,** the import skips the history, keeps the current-assignment tables up to date as before, and logs *"User import - licence history tables are not present yet; …"*.

**Retention.** History is kept indefinitely: no retention job purges it. Removing people with the **User scope** purge removes their history too.

**Storage.** The first completed refresh writes one row per current assignment: about 600,000 rows for 200,000 users who hold three licences each. After that, each refresh writes one row per assignment change, plus one seat-count row per licence type.

**Check that it is working** once a user import has completed:

```sql
-- One row per completed licence refresh
SELECT TOP 5 * FROM dbo.license_refresh_runs ORDER BY id DESC;

-- After a completed refresh, the open history rows should match the current assignments
SELECT
    (SELECT COUNT(*) FROM dbo.user_license_history WHERE valid_to_utc IS NULL) AS open_history_rows,
    (SELECT COUNT(*) FROM (SELECT DISTINCT user_id, license_type_id
                           FROM dbo.user_license_type_lookups) AS l) AS current_assignments;

-- Seat counts recorded by the latest refresh
SELECT * FROM dbo.license_seat_count_history
WHERE refresh_run_id = (SELECT MAX(id) FROM dbo.license_refresh_runs);
```

To watch it record a change, remove a licence from a test user in the Microsoft 365 admin centre. After the next user import completes, that user's history row has a `valid_to_utc`. Assign the licence again, and the following import opens a new row.

## Web Sessions

These tables are specific for web-browsing activity only.

| Table Name    | Comments                                                                                                     |
| -| -|
| browsers      | Browser-name (includes version). "Edge", "Chrome", etc.                                                      |
| cities        | Cities lookup. Names only.                                                                                   |
| countries     | Every country any user has browsed from. Names only.                                                         |
| devices       | Devices lookup. PC, mobile, etc. Names only.                                                                 |
| hits          | Every hit tracked, linked to a parent session. It has various lookup foreign keys.                           |
| page_titles   | Page-title lookups.                                                                                          |
| provinces     | Provinces lookup. Names only.                                                                                |
| operating_systems | Operating system name lookup. Names only.                                                                 |
| sessions      | A single session that will have 1+ hit. Contains a session ID                                                |
| searches      | A search done by a user. Linked to a search-term and session.                                                |
| search_terms  | Search term lookup table.                                                                                    |
| page_likes    | Which users have liked which pages                                                                           |
| page_comments | Comments left on pages by whom. Comments have an optional parent ID if they are replies to another comment.  |

## SharePoint Files

| Table Name                       | Comments                                                                                                                                                                                                                                                          |
| -| -|
| file_metadata_property_values    | List properties for files seen in SharePoint. Populated by user web-traffic only to avoid needing application SharePoint site read permissions.   Also includes the taxonomy tag ID if the property is of that type.  Values longer than 1000 chars are ignored.  |
| file_field_definitions           | List of property names used in pages. Field names that are \> 100 chars in name length or that start "vti_x005f" (system fields) are ignored.                                                                                                                     |
| hits_clicked_elements            | Clicks made during a hit – URL, CSS class-names of the link, link title is included. The related hit is part of a session.                                                                                                                                        |
| hits_clicked_element_titles      | Clicked link titles lookup table.                                                                                                                                                                                                                                 |
| hits_clicked_element_class_names | Clicked link CSS names lookup table.                                                                                                                                                                                                                              |
| page_likes                       | Who liked which URL, and when. If users "unlike" something a "deleted" value is set.                                                                                                                                                                              |
| page_comments                    | Who commented on what page (URL) and when, with sentiment and language detection results if enabled in solution (otherwise null values for sentiment and language). If users delete a comment a "deleted" value is set.                                           |

As noted above, only links that don’t suppress the click event are tracked.

## Microsoft 365 Activity Tables

There are two types of imports: daily and weekly aggregate.

The daily activity tables will have 1 new record per day, per active user (or Yammer group in the example of Yammer group activity). The system requests statistics per identity for each day (24 hour period) from "today", back 7 days and updates the SQL tables for data received during that period.

Weekly aggregate tables refresh when the aggregate statistics are refreshed on the Sunday for the previous week.

Usually there’s up to a 2-3 day delay in activity to it being seen in the import.

| Table Name                      | Comments                                                                                                                                                                                                                                                                                                      |
| -| -|
| sharepoint_user_activity_log    | **Per user, per day:** User activity within SharePoint; online or via client applications (OneDrive etc). Per user: files shared, synced, and viewed/edited.  More information: <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/sharepoint-activity-ww?view=o365-worldwide>           |
| sharepoint_sites_file_stats_log | **Per site, per week**: Site usage statistics. Total vs active file counts, space used, etc. Statistics table is added to every Sunday for the previous week.  More information: <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/sharepoint-site-usage-ww?view=o365-worldwide>        |
| onedrive_user_activity_log      | **Per user, per day:** User activity within OneDrive; online or via client applications (OneDrive etc). Per user: files shared, synced, and viewed/edited.  More information: <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/onedrive-for-business-activity-ww?view=o365-worldwide>  |
| onedrive_usage_activity_log     | **Per user, per day:** User usage data for users. Active files storage used, etc - <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/onedrive-for-business-usage-ww?view=o365-worldwide>                                                                                                |
| outlook_user_activity_log       | **Per user, per day:** User activity within Outlook; online or via client applications (OneDrive etc). Per user: number of emails sent & received; meetings joined & attended.  <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/email-activity-ww?view=o365-worldwide>                |
| yammer_device_activity_log      | **Per user, per day:** Whether a user used: web, Windows Phone, Android, iPhone, iPad, or other devices to access Yammer.  <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/yammer-device-usage-report-ww?view=o365-worldwide>                                                         |
| yammer_group_activity_log       | **Per group**: posts, reads, likes, and members.   <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/yammer-groups-activity-report-ww?view=o365-worldwide>                                                                                                                              |
| yammer_user_activity_log        | **Per user, per day:** posts, reads, likes.  <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/yammer-activity-report-ww?view=o365-worldwide>                                                                                                                                           |
| platform_user_activity_log      | **Per user, per day:** which apps are used on which platforms (e.g. "excel_windows"). Use of app on any platform is also included (e.g. "excel").  <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft365-apps-usage-ww?view=o365-worldwide>                                    |

## Audit Activity Tables

These tables are used exclusively for activity imports. The main tables are covered here – not all.

The population of these tables depends on what activity is being imported. The possible import workloads are:

* SharePoint.
* Azure Active Directory.
* General.
* Exchange.
* DLP (not imported by default).

All the workload specific tables join back to the common table for common event-data.

| Table Name                 | Comments                                                                                                                 |
| -| -|
| audit_events               | Common events table to all workloads. Contains user, date-time, etc. `operation_id` is a nullable FK to `event_operations.id`; the supporting index `IX_operation_id` and FK `FK_audit_events_event_operations` are restored by the **Audit Events FK Upgrade** for any database that was upgraded through the legacy `Audit Log Migration.sql` path — see [Audit Events FK Upgrade](Audit%20Events%20FK%20Upgrade) before applying this release on a large database. |
| event_meta_sharepoint      | SharePoint specific event data. Foreign-keys to file-extensions, file-names, related SharePoint Web, item-type, and URL. |
| event_meta_exchange        | Exchange specific event data. Only extra data is "object ID".                                                            |
| event_meta_general         | General auditing data. Only extra data is "workload".                                                                    |
| event_meta_azure_ad        | Azure AD auditing events. No extra data.                                                                                 |
| ignored_audit_events       | Events that’ve been ignored (weren’t relevant to import)                                                                 |
| processed_audit_events     | **Legacy — created on a fresh install but not written or read by the current importer.** De-duplication is driven from `audit_events` and `ignored_audit_events` instead. |
| event_file_ext             | File extension lookup table for audit events.                                                                            |
| event_file_names           | File name lookup table for audit events.                                                                                 |
| event_operations           | Operation name lookup table – FilePreviewed, FileCheckedOut, New-Mailbox, etc.                                           |
| event_types                | SharePoint event item-type lookup table (file, page, web, folder, etc).                                                  |

**Note**: the workloads that are imported are defined in "ContentTypesListAsString" configuration key of the activity importer.

### Retired tables (`RetireUnusedAuditYammerStreamTables`)

Four unused feature areas — eight tables in all — were retired by the `RetireUnusedAuditYammerStreamTables` migration. **Nothing in the product read them back**, so no report, lookup page or export loses data.

| Tables | Why they went |
| -| -|
| `audit_event_prop_names`, `audit_event_prop_vals`, `audit_event_exchange_props`, `audit_event_azure_ad_props` | Stored the Activity API's `ExtendedProperties` bag for Exchange and Entra ID events. Nothing ever read them, and they cost two lookup round-trips plus a row per property **per event** on the importer's hottest path. |
| `yammer_messages`, `yammer_msg_to_stream` | A legacy Viva Engage (Yammer) **message** import that no longer exists in the codebase — nothing has written to them for years. |
| `stream_videos`, `event_meta_stream` | Backed Microsoft Stream (Classic) audit events. Stream Classic has been retired by Microsoft. Stream records that still arrive are now imported as generic events (`audit_events` + `event_meta_general`, which keeps the raw record JSON), so **no audit coverage is lost**. |

> **Your historic data is not deleted.** Each group is dropped **only if every table in that group is empty** — i.e. on fresh installs and tenants that never accumulated the data. If any table in a group holds a single row, that whole group is left completely untouched and the migration logs that it was retained. The three groups are evaluated independently, so a tenant with Exchange extended properties still gets the Yammer and Stream tables cleaned up. `stream_videos` is also referenced by `yammer_msg_to_stream`, so if Yammer messages are kept, `event_meta_stream` is still dropped but `stream_videos` is retained.
>
> Admins who want the storage back can drop any retained table by hand after upgrading. The migration is re-runnable and is a no-op once a group has gone.

**This does not affect the Viva Engage (Yammer) usage reports.** `yammer_user_activity_log`, `yammer_group_activity_log`, `yammer_device_activity_log` and the `yammer_groups` lookup are a different import and are unchanged.

**Views.** Reporting views are only rewritten when the tables they read actually go: `events_view_azure_ad` and `events_view_exchange` lose their `extended_properties_count` column (every other column is unchanged), and `events_view_stream` is dropped outright. A customer who keeps their data keeps their views working.

**Upgrade time:** effectively instant. The emptiness test is an `EXISTS` (not `COUNT(*)`), and the drop path only ever runs against empty tables — no index build or table rewrite is involved, so no maintenance window is needed.

## Power Platform

These tables hold adoption-signal data for Power Apps, Power Automate, Power BI, and Copilot Studio audit events. They are populated from two audit log sources:

* The legacy `Workload="PowerApps"` / `Workload="MicrosoftFlow"` events (top-level fields).
* The newer unified Power Platform admin activity feed (`Workload="PowerPlatform"`, `RecordType=256`), which carries data inside a property collection of OpenTelemetry-style name/value pairs.

The importer maps both shapes into the same set of tables, so reports do not need to know which feed an event came from. No additional Graph or Microsoft 365 permissions are required beyond the existing `ActivityFeed.Read` used for all other audit imports.

All event-meta tables join back to `audit_events` via `event_id` (1:1, primary-key) for common event fields (`user_id`, `time_stamp`, `operation_id`, etc.).

### Lookup / master tables

| Table Name                  | Comments                                                                                                                                |
| -| -|
| power_app_environments      | Distinct Power Platform environments seen across all events. Columns: `environment_id` (the Power Platform GUID), `name`.                |
| power_platform_client_types | Client type lookup for Power Apps launches (Web, Mobile, Teams, etc.).                                                                  |
| power_platform_connectors   | Distinct connectors referenced by apps and flows. Columns: `name`, `publisher`, `is_premium`.                                            |
| power_apps                  | Power App definitions seen in audit events. Columns: `app_id`, `name`, `environment_id`, `first_seen_at`.                                |
| power_automate_flows        | Power Automate flow definitions seen in audit events. Columns: `flow_id`, `name`, `environment_id`, `first_seen_at`.                     |
| power_bi_workspaces         | Power BI workspaces seen in audit events. Columns: `workspace_id`, `name`.                                                               |
| power_bi_reports            | Power BI reports seen in audit events. Columns: `report_id`, `name`, `report_type`, `workspace_id`, `first_seen_at`.                     |
| power_bi_dashboards         | Power BI dashboards seen in audit events. Columns: `dashboard_id`, `name`, `workspace_id`, `first_seen_at`.                              |
| copilot_studio_bots         | Copilot Studio bots seen in audit events. Columns: `bot_id`, `name`, `environment_id`, `first_seen_at`.                                  |
| power_app_connectors        | Junction table: which connectors a Power App uses. Columns: `power_app_id`, `connector_id` (unique together).                            |
| power_automate_flow_connectors | Junction table: which connectors a flow uses. Columns: `flow_id`, `connector_id` (unique together).                                  |

### Event-meta tables

These all have an `event_id` FK to `audit_events.id` (PK is 1:1 with the audit event, except the share tables which use a synthetic `id` because there can be multiple share targets per event).

| Table Name                            | Comments                                                                                                                                                                  |
| -| -|
| event_meta_power_app                  | Power Apps launch/use events. Columns: `power_app_id`, `app_session_id`, `client_type_id`.                                                                                |
| event_meta_power_app_share            | Power Apps share events. Columns: `power_app_id`, `shared_with_user_id`, `role_name`. Unique on `(event_id, shared_with_user_id)`.                                        |
| event_meta_power_automate_flow        | Power Automate flow events (run started, edited, etc.). Columns: `flow_id`, `run_id`.                                                                                     |
| event_meta_power_automate_flow_share  | Power Automate flow share events. Columns: `flow_id`, `shared_with_user_id`, `role_name`. Unique on `(event_id, shared_with_user_id)`.                                    |
| event_meta_power_bi                   | Power BI events. Columns: `workspace_id`, `report_id`, `dashboard_id`. Populated only for adoption-relevant Power BI events (e.g. `ViewReport`).                          |
| event_meta_copilot_studio             | Copilot Studio bot events. Columns: `bot_id`.                                                                                                                             |

## Teams

These tables are specific for Teams activity only.

| Table Name                       | Comments                                                                                                                               |
| -| -|
| teams                            | Teams definitions – discovered date, last refresh date, Graph ID, and name                                                             |
| teams_channel_stats_log          | Daily log of stats for all channels - \# chats, and sentiment score for the day.                                                       |
| teams_channel_stats_log_keywords | Lookup table linking a keyword to a channel-stats log                                                                                  |
| teams_channel_stats_log_langs    | Lookup table linking a language to a channel-stats log                                                                                 |
| teams_channel_tabs_log           | Daily log of which tabs are on which channels.                                                                                         |
| teams_channels                   | Team channels definitions – Graph ID, name, and parent Team                                                                            |
| teams_tabs                       | Tabs definitions – URL, add-on ID, Graph ID, and name                                                                                  |
| teams_user_activity_log          | Aggregate stats for Teams users per day – counts for private chats, meetings, and calls.                                               |
| teams_user_device_usage_log      | Aggregate stats for Teams user device usage per day – whether users used Teams on: web, Windows Phone, Android, iOS, Mac, and Windows. |
| team_membership_log              | Daily log of membership to a team – user & team for a given date.                                                                      |
| team_owners                      | Current owners of each Team – user, and Team lookups.                                                                                  |
| teams_channel_user_log           | Per-user activity for a team channel on a given date – posts, replies, mentions made and received.                                     |
| teams_user_channel_reactions     | User reactions in team channels – reaction type, user, channel, and date.                                                              |
| teams_reaction_types             | Reaction type lookup table (like, heart, etc).                                                                                         |

> **Retired: Teams add-on / app-install tracking** (`DeprecateTeamsAddons`, issue #278). `teams_addons`, `teams_addons_log` and `teams_addons_user_installed_log` are no longer written, and the `TeamAddOnDefinition` / `TeamAddOnLog` / `UserAppsLog` entities were removed along with the per-user Graph call they needed.
>
> `teams_addons_user_installed_log` wrote one row **per user, per installed app, per metadata cycle** — at this solution's 200,000-user baseline with ~20 apps per user that is roughly 4M rows/day, over a billion a year. It became the largest table in the product by both row count and storage, larger than `audit_events`, to feed a single lookup category.
>
> As with the other retirements, the three tables are **dropped only if all three are empty**; if you hold data they are retained read-only along with their reporting views. See also [Data Collection → Per-user Teams apps tracking (removed)](Data%20Collection#per-user-teams-apps-tracking-removed).

## Calls

These tables are specific for Teams & Skype calls activity only.

| Table Name                   | Comments                                                                                                 |
| -| -|
| call_records                 | List of calls made – organizer, call-type, Graph ID, start and end.                                      |
| call_failures                | List of call failures – parent call, reason given, stage of failure                                      |
| call_feedback                | Call feedback given by users – parent call, rating, extra comments, user in question.                    |
| call_modalities              | Call modalities lookup table (audio, video, screenshare, etc).                                           |
| call_session_call_modalities | List of modalities used in any given call session – parent call, and modality used.                      |
| call_sessions                | Sessions in a call. Anyone joining a call will have their own session in the call – attendee, start, end |
| call_types                   | Type of call lookup table only                                                                           |

## Stream

**Retired.** Microsoft Stream (Classic) has been retired by Microsoft, so no tenant produces these events any more. `stream_videos` and `event_meta_stream` were removed by the `RetireUnusedAuditYammerStreamTables` migration — see [Retired tables](#retired-tables-retireunusedaudityammerstreamtables) for exactly when they are dropped and when they are retained.

Stream records that do still arrive are imported as **generic events** (`audit_events` plus `event_meta_general`, which keeps the raw record JSON), so no audit coverage is lost.

## Yammer

These tables are specific for Viva Engage (Yammer) activity only. See also `yammer_user_activity_log` under [Microsoft 365 Activity Tables](#microsoft-365-activity-tables) and the `yammer_groups` lookup under [Common/Lookup Tables](#commonlookup-tables).

| Table Name                 | Comments                                                                                                |
| -| -|
| yammer_device_activity_log | With what devices are users accessing Yammer                                                            |
| yammer_group_activity_log  | Activity per group: messages posted, read, liked, number of members                                     |

> **Retired:** `yammer_messages` and `yammer_msg_to_stream` belonged to a legacy Viva Engage **message** import that no longer exists in the codebase, and were removed by the `RetireUnusedAuditYammerStreamTables` migration. The Viva Engage **usage report** import above is unaffected.

## Copilot

These tables are specific for Microsoft 365 Copilot activity tracking. See [Copilot analytics](Copilot) for what each feed collects and how to turn the optional ones on.

### Copilot interactions (audit feed)

Requires the **`Copilot`** flag in `ImportJobSettings` (off by default), which subscribes the importer to the `Audit.General` feed. No extra Entra permission beyond the `ActivityFeed.Read` the activity import already holds.

| Table Name                                | Comments                                                                                                          |
| -| -|
| copilot_chats                             | Raw Copilot audit records: app host, agent, thread ID, client region, log version and credit estimates. Existing denormalised `user_id`/`time_stamp` support reports. The upcoming nullable **`conversation_id`** is a separate metadata-only add, not another historical backfill. |
| copilot_chat_duplicates *(upcoming)*       | Additional records belonging to a counted turn: extra `event_id`, timestamp, `counted_event_id` and reason (`1` runtime twin, `2` runtime echo). Raw records remain; turn-aware queries exclude extra records while retaining constituent evidence where needed. |
| copilot_event_files                       | Copilot events related to files – file extension, file name, URL, and site lookups. First file context only.      |
| copilot_event_meetings                    | Copilot events related to online meetings – links to online_meetings table. First meeting context only.           |
| copilot_event_contexts                    | **Every** context on the interaction, unresolved and verbatim — not just the first file or meeting.                |
| copilot_event_context_types               | Lookup for context types (`docx`, `TeamsMeeting`, …).                                                             |
| copilot_agents                            | Copilot agent definitions – name, agent ID, and `is_custom_agent`: `1` customer-built, `0` Microsoft's own, `NULL` not known. See [Copilot – Agent type](Copilot#agent-type-who-made-it-and-what-kind-it-is). |
| copilot_event_accessed_resources          | Junction table linking copilot events to accessed resources with type, action, list item ID, name, URL, and sensitivity label. |
| copilot_event_accessed_resource_actions   | Lookup for the action performed against a resource (`Read`, …). A resource both read and written in one interaction is now two rows rather than one collapsed row. |
| copilot_event_accessed_resource_ids       | Lookup table for accessed resource IDs.                                                                           |
| copilot_event_accessed_resource_names     | Lookup table for accessed resource names.                                                                         |
| copilot_event_accessed_resource_site_urls | Lookup table for accessed resource site URLs.                                                                     |
| copilot_event_accessed_resource_types     | Lookup table for accessed resource types.                                                                         |
| sensitivity_labels                        | Sensitivity label IDs lookup table. Shared across event types.                                                    |
| copilot_event_messages                    | Prompt and response messages – message ID, size, and which of the two it is. **No message text.**                 |
| copilot_ai_models                         | AI model names lookup table (e.g. deep reasoning models), with provider and version.                              |
| copilot_event_ai_models                   | Junction table linking copilot events to AI models used in generating responses.                                  |
| copilot_ai_system_plugins                 | Plugins/connectors that grounded an answer – ID, name and version. A version change is stored as a new row rather than rewriting the existing one, so history stays accurate. |
| copilot_event_ai_system_plugins           | Junction table linking copilot events to the plugins that grounded them.                                          |
| online_meetings                           | Online meeting definitions – name, meeting ID, and creation date.                                                 |

### Copilot usage reports (optional)

Microsoft's **own** official Copilot usage figures, from the Graph reporting API — the same numbers the Microsoft 365 admin centre shows. Config flag `GraphCopilotUsageReports`, off by default; needs `Reports.Read.All`.

| Table Name                     | Comments                                                                                                      |
| -| -|
| copilot_user_count_log         | Copilot user-count summary **and** trend reports.                                                             |
| copilot_usage_user_activity_log | Per-user Copilot usage detail.                                                                               |
| copilot_usage_report_import_log | One row per import run, so the Health page can show whether the last run succeeded.                          |
| cowork_usage_user_activity_log | **Always empty.** Created for a per-user Cowork usage report that Microsoft Graph doesn't provide, so nothing ever wrote to it. The next stable release after build 1846 removes the import that tried; the table is kept so that the schema doesn't change. See [Known issues](Known%20Issues#daily-graphhttp-400-exceptions-for-getmicrosoft365copilotcoworkusageuserdetail). |

> **Retention:** these tables had no age bound before and grew forever. `Clean Old Data Data.sql` now purges them in 10,000-row batches. That script is **not** deployed by the installer — see [Updating the solution](Updating%20the%20solution).

### Copilot AI interaction history / prompt history (optional)

Derived statistics about prompts. Config flag `CopilotInteractionHistory`, off by default; needs `AiEnterpriseInteraction.Read.All`, which the installer does **not** request. **Prompt text and response text are never stored.**

| Table Name                          | Comments                                                                                                       |
| -| -|
| copilot_interactions                | One row per interaction: body character/word counts, attachment / link / mention / context counts, response latency, app class, conversation type, locale and device. Plus, when [Cognitive Services](Configuration%20Reference#cognitive-services-optional) is configured, a detected language and a positive-sentiment confidence score (0.0–1.0). |
| copilot_interaction_sessions        | Conversation/session grouping for the interactions above.                                                      |
| copilot_interaction_keywords        | Keywords extracted by Azure AI Language. Only populated when Cognitive Services is configured.                  |
| copilot_interaction_user_watermarks | How far the import got **per user**. Deliberately **not** cleaned by the retention job — deleting it would make the next run re-scan every user's whole backfill window. |
| copilot_interaction_types           | Lookup.                                                                                                        |
| copilot_interaction_app_classes     | Lookup.                                                                                                        |
| copilot_interaction_conversation_types | Lookup.                                                                                                     |
| copilot_interaction_locales         | Lookup.                                                                                                        |
| copilot_interaction_devices         | Lookup.                                                                                                        |
| copilot_interaction_import_log      | One row per import run, for the Health page.                                                                   |

> **Privacy:** enabling cognitive enrichment sends prompt text to Azure AI Language for analysis. The extracted keywords that come back **are** stored, and a keyword can amount to a whole short prompt. See [Security Model → Copilot prompt content](Security%20Model#copilot-prompt-content).

### Prompt categories (upcoming, optional)

| Table | Stored facts |
|---|---|
| `copilot_prompt_taxonomies` | Immutable content-addressed version and administrator category definitions; no prompt content |
| `copilot_prompt_classifications` | One interaction-linked fact: stable category ID, taxonomy version and nullable administrator-authored human-mode annotation |

Processing opt-in/configuration and the latest ten run counters are in `AnalyticsState` / **`PromptCategories`**, not a SQL run-log table. Prompt text, model rationale and arbitrary model output are not persisted. The fact FK cascades with interaction erasure; current retention/user-purge SQL also removes facts first. Taxonomy definitions are retained to interpret historical versions. See [Prompt categories](Prompt%20Categories).

### Agent 365 package catalog (upcoming, optional)

| Table | Purpose |
|---|---|
| `copilot_agent_catalog_import_log` | Catalog run status, start/completion time, counts and bounded error |
| `copilot_agent_packages` | Per-completed-snapshot documented package metadata/aggregate metrics; presence flag distinguishes explicit null last-use from missing usage |
| `copilot_agent_package_elements` | Documented package element type/ID relationships within that snapshot |

An incomplete run does not replace the last completed snapshot. Catalog counts are **not per-person analytics or billed usage**, and unverified package/audit IDs are not owner/billing joins. See [Agent 365 package catalog](Agent%20365%20Package%20Catalog).

## Data Loss Prevention (DLP)

Two different sources, deliberately kept apart because only one of them can attribute a block to an agent. See [DLP impact on Copilot](Copilot#dlp-impact-on-copilot).

| Table Name         | Comments                                                                                                                   |
| -| -|
| copilot_dlp_events | One row per (blocked or audited resource × policy × rule) on a Copilot interaction. Links to `copilot_chats`, so the agent and user come with it. Carries `is_blocked` — see the blocked vs audited-only distinction below. **Needs no extra permission and no DLP toggle**; it reads the Copilot audit records the `Copilot` import already brings in. |
| dlp_rule_matches   | Tenant-wide rule matches from the separate `DLP.All` feed (Exchange, SharePoint/OneDrive, endpoint). Links to `audit_events`. **No agent identity** — these records carry the literal `UserKey = "DlpAgent"`. Optional: needs `ImportDlp` plus `ActivityFeed.ReadDlp` consent. |
| dlp_policies       | Policy lookup – policy ID and name. Shared by both sources.                                                                |
| dlp_rules          | Rule lookup – rule ID, name, parent policy, severity and **rule mode**. Shared by both sources.                            |
| dlp_actions        | Action lookup. Shared by both sources.                                                                                     |

> **`is_blocked` is not "a policy matched".** A rule can list `BlockAccess` and still block nothing because it is running in **simulation** (`RuleMode = "Audit only"`), so blocked and audited-only are never merged. An access failure carrying **no** policy detail is treated as *not DLP at all* (usually a deleted file or a permissions problem), and an unrecognised action is treated as non-blocking rather than inventing a block.
>
> **Privacy:** the solution records that a policy fired — policy, rule, severity, action and the affected resource's name and sensitivity label — and never the content that triggered it.

## Agent costs

What Microsoft charges you for **Copilot Studio agents**, and what agent workloads cost in **Azure**. Both imports are optional and off by default, and each needs its own grant — see [Agent costs](Agent%20Costs).

| Table Name                       | Comments                                                                                                                  |
| -| -|
| copilot_studio_credit_daily      | Agent/environment/day/billing-slice credits. In the upcoming import these are derived from delegated user/resource reads; `distinct_users` counts contributing people per slice and must **not** be summed across slices/days. Model/tool/knowledge/channel columns are not a claim that the current API reports them; the displayed feature/harness reflects returned billing evidence. |
| copilot_studio_credit_user_daily | **Per person, per agent, per day**: billed credits, identified by Entra object ID and resolved to `user_id` where the directory match succeeds. Unresolved people still have their credits counted, and are retried on later import cycles. |
| copilot_studio_credit_capacity   | Tenant credit capacity snapshots – entitled, consumed, allocated, available, pay-as-you-go consumed, and status.           |
| azure_cost_daily                 | Daily Azure spend for the subscriptions and meters you point it at – scope, subscription, resource, resource group, service, meter category/sub-category/name, cost, currency, quantity and whether the figure is still an estimate. Deduplicated on `row_hash`. |
| agent_cost_import_log            | One row per import run – name, window, rows read/saved and any error, for the Health page.                                 |

> **Upcoming consumption is delegated; capacity stays app-only.** Derived agent/person rows cover only consumption Microsoft attributes to people; a capacity total can include more. Copilot Studio capacity is not Cowork funding. Azure is resource-scoped, so `azure_cost_daily` cannot attribute a charge to an individual.

## Email

These tables are populated by the optional Sent Email Import feature, which reads each user's `sentitems` folder via Microsoft Graph. Requires the `Mail.Read` Graph application permission.

| Table Name             | Comments                                                                                                                                                                                                                                                                                                                                |
| -| -|
| sent_emails            | One row **per sent message**. Columns: `subject`, `sent_date`, `graph_message_id` (the Graph message ID, unique), `cognitive_score` (optional positive-sentiment score from Azure AI Language), `from_address_id`, and `user_id` (the sender). Recipients live in `sent_email_recipients` so message-level fields are not duplicated. |
| sent_email_recipients  | Intermediary table linking `sent_emails` to recipient `email_addresses`. Columns: `sent_email_id`, `recipient_address_id`. Unique index on `(sent_email_id, recipient_address_id)`. Cascades on `sent_emails` delete.                                                                                                                  |
| email_addresses        | Lookup table for sender and recipient email addresses referenced by `sent_emails.from_address_id` and `sent_email_recipients.recipient_address_id`.                                                                                                                                                                                    |

## Reporting dimensions

Date and time dimension tables, created by the `v1-0-8` migration and joined by the reporting views.

| Table Name | Comments                                                                                          |
| -| -|
| DimDate    | Standard date dimension – one row per calendar day, with the usual year/quarter/month/day parts.  |
| DimTime    | Standard time-of-day dimension.                                                                   |

## `profiling` schema

These live in the **`profiling`** schema, not `dbo`. They are created by the SQL extension scripts that `DatabaseUpgrader` runs on every standard database upgrade, and they back the weekly activity/usage reporting and the profiling pipeline's own operational log.

| Table Name                            | Comments                                                                       |
| -| -|
| profiling.ActivitiesWeekly            | **Long / EAV.** One row per user × week × metric, keyed `(user_id, MetricDate, Metric)` with an `INT` sum. |
| profiling.ActivitiesWeeklyColumns     | **Wide.** The same data as `ActivitiesWeekly`, pivoted: one row per `(user_id, date)` with ~70 `BIGINT` metric columns (OneDrive / Email / SharePoint / Teams / Viva Engage / **Copilot**, including per-Copilot-app). |
| profiling.UsageWeekly                 | **Wide, boolean.** One row per `(user_id, date)` with ~50 `BIT` "did this user use platform X this week" flags (Teams device, Office app × OS, Viva Engage device). |
| profiling.TraceLogs                   | Operational log for the profiling compile pipeline.                            |

## Portal settings

Settings that portal administrators make in the web portal, kept in the analytics database so they share its backups and point-in-time restore.

| Table Name            | Comments                                                                                                  |
| -| -|
| portal_global_filters | The administrator's [report filter](Report%20Filter): at most one row, holding the filter definition (`filter_json`), a `revision` that makes concurrent saves fail rather than overwrite each other, and when and by whom it was last saved (`modified_utc`, `modified_by`). Created empty by the `202610011330001_PortalGlobalFilter` migration, from the next stable release after build 1846. No row, or an empty `filter_json`, means no filter. |

## Miscellaneous Tables
These tables are for any other use.

| Table Name               | Comments                                                                      |
| -| -|
| o365_client_applications | List of Microsoft 365 client applications – name and Microsoft IDs for each one. |
| sys_telemetry_reports    | Telemetry report contents sent to Microsoft (disabled by default).            |
| sys_configs              | Configurations applied to system from control-panel.                          |
| orgs                   | Organisation definitions. Used with org_urls to determine import scope.        |
| org_urls               | URLs used for importing activity from Microsoft 365. URL base and exact match.    |
| import_log             | Debugging import log entries – message, machine name, timestamp.               |
| group_crawl_config     | Groups/Teams crawl configuration – Graph ID and include/exclude flag.          |
| __MigrationHistory      | Entity Framework 6 migration log. Do not edit!                                |
