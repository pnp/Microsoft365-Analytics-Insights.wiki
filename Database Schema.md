The result of the analytics imports is a single SQL Server database, which forms the basis for all the insights that can be extracted from the customers’ Microsoft 365 usage.

The tables are created by Entity Framework when either web-job encounters a blank database.

These are what each table is used for & the data each one contains. No other storage facility is used to store analytics data.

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

User data is populated for all users on 1st execution, then only updated users from thereon (assuming the delta key is found in Redis).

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
| event_meta_stream          | Stream events. Lookups to "client application", and "video".                                                             |
| ignored_audit_events       | Events that’ve been ignored (weren’t relevant to import)                                                                 |
| audit_event_azure_ad_props | Extra properties sent from Activity API for Azure AD events.                                                             |
| audit_event_exchange_props | Extra properties sent from Activity API for Exchange events.                                                             |
| audit_event_prop_names     | Property name lookup table for extended audit event properties.                                                          |
| audit_event_prop_vals      | Property value lookup table for extended audit event properties.                                                         |
| event_file_ext             | File extension lookup table for audit events.                                                                            |
| event_file_names           | File name lookup table for audit events.                                                                                 |
| event_operations           | Operation name lookup table – FilePreviewed, FileCheckedOut, New-Mailbox, etc.                                           |
| event_types                | SharePoint event item-type lookup table (file, page, web, folder, etc).                                                  |

**Note**: the workloads that are imported are defined in "ContentTypesListAsString" configuration key of the activity importer.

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
| teams_addons                     | Teams add-on definitions – add-on type, published state, Graph ID, and name                                                            |
| teams_addons_log                 | Daily log of which add-ons are installed on which teams.                                                                               |
| teams_channel_stats_log          | Daily log of stats for all channels - \# chats, and sentiment score for the day.                                                       |
| teams_channel_stats_log_keywords | Lookup table linking a keyword to a channel-stats log                                                                                  |
| teams_channel_stats_log_langs    | Lookup table linking a language to a channel-stats log                                                                                 |
| teams_channel_tabs_log           | Daily log of tabs installed on which channels.                                                                                         |
| teams_channels                   | Team channels definitions – Graph ID, name, and parent Team                                                                            |
| teams_tabs                       | Tabs definitions – URL, add-on ID, Graph ID, and name                                                                                  |
| teams_user_activity_log          | Aggregate stats for Teams users per day – counts for private chats, meetings, and calls.                                               |
| teams_user_device_usage_log      | Aggregate stats for Teams user device usage per day – whether users used Teams on: web, Windows Phone, Android, iOS, Mac, and Windows. |
| team_membership_log              | Daily log of membership to a team – user & team for a given date.                                                                      |
| team_owners                      | Current owners of each Team – user, and Team lookups.                                                                                  |
| teams_channel_user_log           | Per-user activity for a team channel on a given date – posts, replies, mentions made and received.                                     |
| teams_channel_tabs_log           | Daily log of which tabs are on which channels.                                                                                         |
| teams_user_channel_reactions     | User reactions in team channels – reaction type, user, channel, and date.                                                              |
| teams_reaction_types             | Reaction type lookup table (like, heart, etc).                                                                                         |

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

These tables are specific for Stream Videos activity only.

| Table Name    | Comments                                                                  |
| -| -|
| stream_videos | Definition of videos seen anywhere in analytics – name, and ID of stream  |

## Yammer

These tables are specific for Yammer activity only.

| Table Name                 | Comments                                                                                                |
| -| -|
| yammer_messages            | Messages imported from Yammer – sender, created, Yammer ID, "reply to" ID, like count, followers count. |
| yammer_msg_to_stream       | Lookup table for linking Stream videos to Yammer messages for messages that have videos embedded.       |
| yammer_device_activity_log | With what devices are users accessing Yammer                                                            |
| yammer_group_activity_log  | Activity per group: messages posted, read, liked, number of members                                     |

## Copilot

These tables are specific for Microsoft 365 Copilot activity tracking.

| Table Name                                | Comments                                                                                                          |
| -| -|
| copilot_chats                             | Copilot interaction events – app host, agent reference, and credit estimates. Links back to a common audit event. |
| copilot_event_files                       | Copilot events related to files – file extension, file name, URL, and site lookups.                               |
| copilot_event_meetings                    | Copilot events related to online meetings – links to online_meetings table.                                       |
| copilot_agents                            | Copilot agent definitions – name, agent ID, and whether it is a custom agent.                                     |
| copilot_event_accessed_resources          | Junction table linking copilot events to accessed resources with type, name, URL, and sensitivity label.          |
| copilot_event_accessed_resource_ids       | Lookup table for accessed resource IDs.                                                                           |
| copilot_event_accessed_resource_names     | Lookup table for accessed resource names.                                                                         |
| copilot_event_accessed_resource_site_urls | Lookup table for accessed resource site URLs.                                                                     |
| copilot_event_accessed_resource_types     | Lookup table for accessed resource types.                                                                         |
| sensitivity_labels                        | Sensitivity label IDs lookup table. Shared across event types.                                                    |
| copilot_event_messages                    | Copilot response messages – message ID linked to a copilot chat event.                                            |
| copilot_ai_models                         | AI model names lookup table (e.g. deep reasoning models).                                                         |
| copilot_event_ai_models                   | Junction table linking copilot events to AI models used in generating responses.                                  |
| online_meetings                           | Online meeting definitions – name, meeting ID, and creation date.                                                 |

## Email

These tables are populated by the optional Sent Email Import feature, which reads each user's `sentitems` folder via Microsoft Graph. Requires the `Mail.Read` Graph application permission.

| Table Name             | Comments                                                                                                                                                                                                                                                                                                                                |
| -| -|
| sent_emails            | One row **per sent message**. Columns: `subject`, `sent_date`, `graph_message_id` (the Graph message ID, unique), `cognitive_score` (optional positive-sentiment score from Azure AI Language), `from_address_id`, and `user_id` (the sender). Recipients live in `sent_email_recipients` so message-level fields are not duplicated. |
| sent_email_recipients  | Intermediary table linking `sent_emails` to recipient `email_addresses`. Columns: `sent_email_id`, `recipient_address_id`. Unique index on `(sent_email_id, recipient_address_id)`. Cascades on `sent_emails` delete.                                                                                                                  |
| email_addresses        | Lookup table for sender and recipient email addresses referenced by `sent_emails.from_address_id` and `sent_email_recipients.recipient_address_id`.                                                                                                                                                                                    |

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
