<a id="guide-topics"></a>
**In this section:** [Database Activity and Web Schema](Database%20Activity%20and%20Web%20Schema) · [Database Collaboration Schema](Database%20Collaboration%20Schema) · [Database Copilot Schema](Database%20Copilot%20Schema) · [Database Reporting and Operations Schema](Database%20Reporting%20and%20Operations%20Schema)

The result of the analytics imports is a single SQL Server database, which forms the basis for all the insights that can be extracted from the customers’ Microsoft 365 usage.

Use the matching installer's schema upgrade to initialise/update reporting tables and SQL extensions before running new binaries. Some newer objects are raw-SQL **migration-owned**, not EF entities or additions to the legacy `Create DB.sql`.

These are what each table is used for & the data each one contains. Analytics facts live in this database, but some operational data that holds tenant content is kept elsewhere: the `DlpHistoricalArchive` partition of the `AnalyticsState` table in Storage (see [Runtime state](Runtime%20State%20Reference)) and, while message tracing is switched on, its captures in Blob storage (see [Message tracing](Message%20Tracing)). Include those in your retention, erasure and backup procedures: SQL retention and the user-scope purge don't touch them.

Runtime configuration/checkpoints and delegated credentials are separate from these reporting facts: they live in **`AnalyticsState` Azure Table storage**, not Redis. See [Configuration reference](Runtime%20State%20Reference#runtime-state-in-azure-table-storage). Portal app roles do not restrict direct SQL/Storage access.

> **Current stable: 1859. Neither 1857 nor 1859 adds a migration, so the schema is as of 1856.** Catalog, turn-pairing and prompt-taxonomy objects require the [1852 additive migration chain](Upgrade%20to%20Build%201852#exact-migration-and-manual-script-order). It has no existing-table index build, backfill or rewrite. 1852 → 1854 added no EF migrations. **1854 → 1856 adds four**: `202610221500001_CopilotAgentNameAndFlagRecency` (three NULLable `copilot_agents` columns), `202610221500002_EventFileExtensionUnicode` (`event_file_ext.extension_name` becomes `nvarchar`), `202610221500003_UniqueOnlineMeetingIds` (removes duplicate `online_meetings` rows and makes `meeting_id` unique) and `202610230900001_AddCopilotCostPreview` (empty `copilot_cost_*` tables for the Copilot credit history preview); see [Upgrade to Build 1856](Upgrade%20to%20Build%201856). Standalone optional repair SQL must not be recorded as a migration.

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
| users         | Users seen by the system. Contains an ID (email address), which can be anonymized if needed, plus the metadata below. Since Stable 1832 it also has `created_utc`, the account's creation date from Microsoft Graph, which Copilot Adoption uses to recognise accounts too new to judge. |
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

### User organisations

Administrator-defined ways of grouping people, such as division or cost centre, managed under **Administration → User organisations** in the web portal. Each organisation type is filled either from an Entra ID attribute during the user import, or from a CSV file uploaded in the portal. Created empty by `202609221200001_UserOrganisations` (Stable 1846). These tables have nothing to do with the much older `orgs` and `org_urls` tables, which scope SharePoint URLs.

| Table Name              | Comments |
| -| -|
| user_org_types          | The organisation types an administrator has defined: name, source (`1` an Entra ID attribute, `2` a CSV upload), the attribute's name, whether it is enabled, and when its values were last refreshed. |
| user_org_values         | The distinct values seen for each type. |
| user_org_assignments    | Which value each user has for each type: at most one per user and type. Deleted with the user. |
| user_org_import_jobs    | One row per CSV upload: mode (replace or merge), status, file name, who started it and when. |
| user_org_import_staging | The parsed rows of an upload, waiting to be merged. |
| user_org_import_changes | What an applied CSV import changed, user by user, kept until that change list has been written to the change log. |

### Licence history

The user import also keeps a record of **who held which licence, and when**, and of each licence type's seat counts, every time it completes a licence refresh. Every licence type is recorded, not only Copilot. Copilot Adoption reads `user_license_history` and `license_refresh_runs` to find who held a Copilot seat during a past date range; see [Copilot Adoption Metrics Reference → The reporting period](Copilot%20Adoption%20Metrics%20Reference#37-the-reporting-period-rolling-windows-and-past-date-ranges). Nothing else in the portal reads these tables yet, and nothing reads `license_seat_count_history`.

> **Available in current stable**, via `202610021200001_LicenceHistory`. History begins at the first completed post-upgrade licence refresh; nothing earlier is backfilled. A one-person refresh in 1854 records its own observation, not a tenant-wide completed refresh.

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
