This page lists every kind of data the solution can collect, if everything is switched on. Most deployments switch on only part of it: each import is a tick box in the installer's **Workloads** section, and needs its own permissions. For the architecture and Azure costs, see [Architecture & costs](Architecture%20and%20Costs); for how the data flows, see [How it works](How%20It%20Works).

<a id="guide-topics"></a>
## At a glance

| Data | Installer switch (**Workloads**) | Details |
|---|---|---|
| **Copilot interactions**: apps, agents, files, meetings, resources, models and estimated credits | Copilot interactions | [Copilot events](Copilot%20and%20Optional%20Data%20Collection#copilot-events) |
| **People and licences**: department, manager, job title, office, licences and licence history | User Entra ID extended metadata | [User information & attributes](#user-information--attributes) |
| Microsoft's Copilot usage reports | Copilot usage reports (Microsoft Graph) | [Copilot usage reports](Copilot%20and%20Optional%20Data%20Collection#copilot-usage-reports-optional) |
| Copilot prompt statistics; full text and response summaries are separate opt-ins | Copilot AI interaction history | [What's collected](Copilot%20and%20Optional%20Data%20Collection#copilot-ai-interaction-history-optional) · [Who can read conversations](Portal%20Permissions#copilot-conversations) |
| DLP impact on Copilot | Copilot interactions; tenant-wide DLP events need DLP policy events | [DLP impact on Copilot](Copilot%20and%20Optional%20Data%20Collection#dlp-impact-on-copilot) |
| Agent costs: billed Copilot Studio credits and Azure spend | Copilot Studio credits; Azure costs | [Agent costs](Copilot%20and%20Optional%20Data%20Collection#agent-costs-optional) |
| Copilot credit history (preview) | Copilot credit history (preview) | [Copilot credit history](Experimental%20Copilot%20Credit%20Connection) |
| Agent 365 package catalog | Agent 365 package catalog | [Microsoft Agent 365 package catalog](#microsoft-agent-365-package-catalog) |
| Microsoft 365 usage: Teams, Outlook, OneDrive, SharePoint, Viva Engage, and apps and platforms | Usage reports (Teams, OneDrive, SharePoint, Yammer, Outlook) | [SharePoint](#sharepoint-usage), [Outlook](#outlook-usage), [OneDrive](#onedrive-usage), [Viva Engage](#viva-engage-yammer-usage) and [apps and platforms](#user-apps-and-platforms-usage) |
| SharePoint page views, clicks, searches, page comments and likes | Web sessions | [SharePoint Online](#sharepoint-online-web-and-audit-log) |
| SharePoint and OneDrive file activity | Audit data (SharePoint) | [SharePoint Online](#sharepoint-online-web-and-audit-log) |
| Teams, channels and membership | Teams + channels adoption | [Teams & calls](#teams--calls) |
| Teams calls and meetings | Call and meetings logs | [Teams & calls](#teams--calls) |
| Power Platform adoption | Power Platform | [Power Platform](Copilot%20and%20Optional%20Data%20Collection#power-platform-adoption-events) |
| Sent email | Sent emails | [Sent email](Copilot%20and%20Optional%20Data%20Collection#sent-email-optional) |
> **Note**: depending on your requirements, not all areas of the solution need to be fully enabled. For all the data to be recorded for each area various permissions are needed, but if only a specific subset of statistics is required, the solution can work on a subset of permissions where appropriate. See [Prerequisites → Permissions](Prerequisites#permissions).

> **Collecting data about some people only**: set `UserGroupsFilter` to limit every import below to the members of named Entra groups. See [Configuration Reference → Restricting imports to Entra groups](Importer%20Tuning%20Reference#restricting-imports-to-entra-groups-usergroupsfilter) for exactly what each import does under a filter.

> **Concealed names in Microsoft 365 usage reports** (since Stable 1856, [PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)): if the tenant's reports setting *Display concealed user, group, and site names in all reports* is on, the usage reports below carry hashes instead of names. The importer then refuses a report whose identities are all concealed and saves nothing from it, rather than creating a placeholder user for each hash as earlier builds did, and tries again each day. Turn the setting off as described in [Prerequisites](Prerequisites#tenant--subscription-configuration). See [Usage reports and email troubleshooting → Usage reports are refused](Usage%20Reports%20and%20Email%20Troubleshooting#usage-reports-are-refused-because-identities-are-concealed). 1856 also deletes the placeholder users that earlier builds created from those hashes, together with their usage-report rows, so totals for the days when names were concealed fall. To keep those rows, set the `CleanUpConcealedIdentityUsers` app setting to `false` before upgrading; see [Usage reports and email troubleshooting → Placeholder users from concealed usage reports](Usage%20Reports%20and%20Email%20Troubleshooting#placeholder-users-from-concealed-usage-reports-are-deleted-after-upgrading).

## SharePoint Online (Web and Audit Log)

Usage focused on web-traffic & file usage activity.

| Element | Description |
|-|-|
| Web-browsing: page hits, clicks & user sessions | Browser sessions (start & end browsing).<br/>Hits in each session with time on page.<br/>Performance data – server-side & client-side rendering times.<br/>User location information: country, province, city.<br/>Browser & device used.<br/>Hit associated site-collection & web.<br/>Links clicked on in each page of a session. Link text, CSS class names, and URL. |
| File activity | File events: view, edit, delete etc, for any files in the configured sites. |
| Searches | Searches made from the SharePoint Online website.|
| Pages metadata | All page properties & metadata associated with visited pages; list properties & taxonomies. |
| Page comments and likes | For SharePoint pages with comments and likes (for the page), they are read by the JavaScript tracker and stored in the SQL database. Comments are stored too with a sentiment score & detected language if a text analytics service is configured. |

> Link clicks tracked where possible. Some links suppress click events so cannot be seen by our tracking code.

> **Since Stable 1859** ([PR #810](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/810)): only tracked site collections are collected from. SharePoint moves between site collections without reloading the page, and AITracker before 1.6.4, as shipped up to Stable 1857, keeps collecting after it moves to a site that isn't tracked: that site's link clicks (text and address), and its address in the exit of the last tracked page. AITracker 1.6.4 and later (Stable 1859 ships 1.6.5) collect nothing there. See [Web tracking setup](Manual%20Install%20Web%20Tracking%20and%20Config#deploy-modern-ui-extension-to-app-catalog).

> **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)): clicks that reach Application Insights late are no longer dropped, and when two people use the same browser session (a shared device, or switching accounts) both people's page views and searches are kept. A day of web traffic that fails to save is tried again on the next cycle, before any later day, and is only given up on, and logged as a gap, after three failed attempts in a row. Earlier builds skipped it at the first failure. See [Web tracking troubleshooting](Web%20Tracking%20Troubleshooting).

## SharePoint Usage

| Element | Description |
|-|-|
| SharePoint user activity, daily. More information on fields in activity reports: [https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide\#which-activity-reports-are-available-in-the-admin-center](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide#which-activity-reports-are-available-in-the-admin-center) | By user: Files viewed or edited. Files synced. Files shared internally. Files shared externally. |
| SharePoint site activity, weekly | By site per week: External Sharing count File Count Active File Count Page View Count Visited Page Count Anonymous Link Count Company Link Count Secure Link for Guest Count Secure Link for Member Count Storage Used (Byte) Storage Allocated (Byte) |

## Teams & Calls

Statistics focused on adoption. All information is historical, and a snapshot kept each day the solution is running.

| Element | Description |
|-|-|
| Teams | Owners & membership. Channels (see below). Add-ins & tabs deployed. |
| Channels in Teams | Tabs deployed. Chat count. Sentiment score of chats. Chat keywords. Chat languages. |
| Teams user activity. More information on fields: <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-teams-user-activity-preview?view=o365-worldwide> | By user: Private chat count. Team chat count. Calls count. Meetings count. Ad-hoc meetings attended count. Ad-hoc meetings organized count. Meetings attended count. Meetings organized count. Scheduled one-time meetings attended count. Scheduled one-time meetings organized count. Scheduled recurring meetings attended count. Scheduled recurring meetings organized count. Audio duration seconds. Video duration seconds. Screenshare duration seconds. |
| Teams’ user device activity | If each user has used: Web interface. iOS. Android. Windows Phone. Mac. Windows. |
| Calls & meetings | Call start & end. Type (group/peer2peer). Call organizer. "Sessions" (each connected person is a separate session) Start & end. Attendee. Modalities (audio/video/screenshare). Quality feedback given (if any): Star-rating. Comments. Failures detected (if any): Reason. Stage. |

> **Teams crawl not importing on Stable builds 1626 to 1854.** On those builds the Teams crawl (teams, owners, membership, channels, tabs and deep chat analytics) finds no Teams. The usage reports and calls aren't affected. Fixed in Stable 1856 ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)); see [Known issues](Known%20Issues#teams-data-stopped-importing-from-stable-build-1626).
>
> **Large meetings** (fixed in Stable 1856, same PR): Microsoft Graph returns a call's sessions 60 at a time, and builds before 1856 stored only the first 60. From 1856 every session is read, and a call whose sessions can't all be read is retried rather than stored incomplete. See [Teams and calls troubleshooting → Calls that fail to import](Teams%20and%20Calls%20Troubleshooting#calls-that-fail-to-import-retries-pauses-and-dead-letters).

## Outlook Usage

High-level Outlook usage statistics.

| Element | Description |
|-|-|
| User activity. More information on fields in activity reports: [https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide\#which-activity-reports-are-available-in-the-admin-center](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide#which-activity-reports-are-available-in-the-admin-center) | By user: Email send count. Email receive count. Email read count. Meeting created count. Meeting interacted count. |
| Sent emails (optional). Read directly from each user's `sentitems` folder via the Graph delta query. Requires the `Mail.Read` Graph application permission. | Per recipient of each sent message: subject, sent date/time, sender address, recipient address, and (optional) Azure AI Language positive-sentiment score for the message body. |

## OneDrive Usage

Statistics focused on adoption. All information is historical, and a snapshot kept each day the solution is running.

| Element | Description |
|-|-|
| User activity. More information on fields in activity reports: [https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide\#which-activity-reports-are-available-in-the-admin-center](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide#which-activity-reports-are-available-in-the-admin-center) | By user: Files viewed or edited. Files synced. Files shared internally. Files shared externally. Storage used in bytes. Active file count. Total file count. |

## Viva Engage (Yammer) Usage

Statistics focused on groups & user activity. All information is historical, and a snapshot kept each day the solution is running.

| Element | Description |
|-|-|
| Yammer activity. More information on fields in activity reports: [https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide\#which-activity-reports-are-available-in-the-admin-center](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/activity-reports?view=o365-worldwide#which-activity-reports-are-available-in-the-admin-center) | By user: Posted count. Read count. Liked count. By group: Posted count. Read count. Liked count. Member count. |

> **The legacy Viva Engage *message* import has been retired.** It had not been written to for years, and its tables (`yammer_messages`, `yammer_msg_to_stream`) were removed by the `RetireUnusedAuditYammerStreamTables` migration. Per-message detail — total/likes/replies/followers counts and the Stream-embed relation — is therefore **no longer collected**. The Viva Engage **usage reports** above are a different import and are unaffected.

## User Apps and Platforms Usage

Statistics that provides the details about which apps and platforms users have used, each day the solution is running.

| Element | Description |
|-|-|
| Microsoft 365 apps usage <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft365-apps-usage-ww?view=o365-worldwide> | By user: Apps (Outlook, Word, Excel, PowerPoint, OneNote, and Teams) Platforms (Windows, Mac, Web, and Mobile) |

## Microsoft Agent 365 package catalog

**Released since 1852; default off.** `Agent365PackageCatalog=True` imports documented catalog/aggregate metrics. It needs an Agent 365 licence and application-consented `CopilotPackages.Read.All`. Catalog metadata is not per-user activity, billed credits or a verified agent-owner join. See [Agent 365 package catalog](Agent%20365%20Package%20Catalog).

### Per-user Teams apps tracking (removed)

**Removed in Stable build 1807.** The solution used to record which Teams apps each user had installed, one row per user per app per day, via `TeamsAppInstallation.ReadForUser.All` and the `GraphUserApps` flag.

It was removed because it grew faster than anything else in the schema for a report almost nobody used. What this means in practice:

- **The import is gone.** No new per-user app-install data is collected.
- **`detail?category=app-installs` in User Data Lookup returns HTTP 400.** Any script or integration calling it directly will start failing.
- **`GraphUserApps` is no longer a config setting.** Older saved configs still load — the flag is ignored.
- **`TeamsAppInstallation.ReadForUser.All` is no longer needed** and can be revoked.
- **Existing history is not deleted.** The three add-on tables are dropped only if all three are empty; if you hold data they are retained read-only, along with their reporting views — but reachable only via SQL and those views, not the API.

## Stream Activity (retired)

**Microsoft Stream (Classic) has been retired by Microsoft**, so no tenant produces these events any more. The dedicated Stream tables (`stream_videos`, `event_meta_stream`) and the Streams-to-Yammer post relation were removed by the `RetireUnusedAuditYammerStreamTables` migration.

Stream records that do still arrive are imported as **generic audit events** (`audit_events` plus `event_meta_general`, which keeps the raw record JSON), so no audit coverage is lost. Existing data is only dropped if the tables are empty — see [Database Schema → Retired tables](Database%20Activity%20and%20Web%20Schema#retired-tables-retireunusedaudityammerstreamtables).

## Misc Audit Data

Every audit workload is opt-in. Records on the subscribed feeds that have no dedicated table are kept as generic audit events (`audit_events` plus `event_meta_general`, which keeps the raw record JSON). The installer subscribes to these feeds, according to the imports you switch on:

| Feed | Subscribed when | Carries |
|-|-|-|
| `Audit.SharePoint` | `ActivityLog=True` | SharePoint and OneDrive audit events |
| `Audit.General` | Copilot interactions or Power Platform is switched on | Copilot interactions, and Power Platform events such as "ViewReport" |
| `DLP.All` | `ImportDlp=True` | Data loss prevention policy events |

The installer never subscribes to `Audit.Exchange` or `Audit.AzureActiveDirectory`, the feeds Microsoft publishes Exchange and Entra ID audit records on, so with its configuration Exchange and Entra ID audit events, such as "New-Mailbox" or "UserLoggedIn", aren't collected. Copilot, Power Platform and DLP are gated separately by their own flags — see [Configuration reference → What to import](Configuration%20Reference#what-to-import--importjobsettings).

## User Information & Attributes

For all users seen by the system & active in Entra ID, this information is read and stored:

| Element | Description |
|-|-|
| Users | Email. UPN. Office location. Usage location. Company name. Department. Job title. Manager. Entra ID identifier. |
| User SKUs | Assigned SKU for each user. |
| Licence history | Observed licence holdings: one record per continuous period, opened/closed when a completed refresh sees a change. Every licence type, not only Copilot. Available in current stable; begins at the first completed post-upgrade refresh, with no pre-existing history recovered. |
| Licence seat counts | Each licence type's consumed and prepaid (enabled, warning and suspended) seat counts, at every licence refresh. Needs `Organization.Read.All`, which the user import already uses to read the tenant's licences. |

Licence history is kept indefinitely. Copilot Adoption reads it to find who held a Copilot seat during a past date range ([user guide](Copilot%20Adoption%20User%20Guide#choosing-the-reporting-period)). See [Database schema → Licence history](Database%20Schema#licence-history).

**Account status** (since Stable 1856, [PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)): disabled and deleted Entra accounts are still never added, but a user the database already holds is marked disabled (`account_enabled = 0`) when their account is disabled or deleted. Earlier builds left leavers enabled. A deleted user's row is not removed, and keeps its other details. See [Troubleshooting → Leavers still show as enabled](User%20Import%20Troubleshooting#leavers-still-show-as-enabled-or-the-number-of-enabled-users-drops-after-upgrading).

The SQL database table schema is explained in [Database schema](Database%20Schema).
