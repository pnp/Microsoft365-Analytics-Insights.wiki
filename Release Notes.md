<a id="guide-topics"></a>
**In this section:** [Archive 1169 to 1433](Release%20Notes%20Archive%201169%20to%201433)

> **This page is a historical archive. It is not the current release notes.**
>
> **Current Latest: [1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)**, published on 12 November 2026 and released through #886. It upgrades 1859 with small groups withheld from readers without See PII across most report pages, Copilot Adoption loading progress and retries, reprocessing or clearing dead-lettered Teams calls from the portal, and importer and installer robustness (PRs #837, #838, #858, #861–#875, #876–#881, #883–#885 and #887–#892). Customer ZIPs remain net48; there are no EF migrations from 1859, and saved installer JSON stays 3.6.0. Bookmarks to *Sign out* and *Connect to Microsoft Teams* stop working. One SQL script is attached: a corrected copy of 1856's `202610230900001_AddCopilotCostPreview` manual script, for DBAs who upgrade by hand. Use [Updating the solution](Updating%20the%20solution#stable-build-1860). The previous Latest, [1859](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1859), published on 5 November 2026, added privacy floors for readers without See PII, secret and log hardening and safer installer re-runs, and moved saved installer JSON to 3.6.0. Standalone repair SQL attached to a release is not a migration.
>
> Current, operator-facing release notes live on **[GitHub Releases](https://github.com/pnp/Microsoft365-Analytics-Insights/releases)** — that is the authoritative source. It keeps the **published stable releases**, from **1427** onwards; testing builds and drafts are removed once they are superseded. From 1604 the notes include the schema migrations each release carries and the upgrade steps they need.
>
> The newest entry below describes changes that shipped in **build 1604**. Anything after that — the Copilot usage reports, prompt history, Copilot Adoption Tool, Licence activity, agent costs, DLP impact on Copilot, Entra ID authentication for Azure SQL, and the audit/Yammer/Stream table retirement — is on GitHub Releases, and the resulting schema is documented in [Database schema](Database%20Schema) and [What data is collected](Data%20Collection).

## build 1604 (DB schema update required)

This release introduces several new features and an important schema repair. **It contains database schema changes that must be applied before the new binaries are run.** If you have a large `audit_events` table (50M+ rows) please read [Audit Events FK Upgrade](Audit%20Events%20FK%20Upgrade) before starting — the FK validation step can take from minutes to hours depending on table size and SQL tier.

### Schema changes

Six new EF migrations are applied:

* `PowerPlatformAuditLogging` — adds the Power Platform adoption tables (Power Apps, Power Automate, Power BI, Copilot Studio). See [Database Schema → Power Platform](Database%20Collaboration%20Schema#power-platform).
* `RemovePowerAppTypesAndFlowRecurrenceTypes` — drops two short-lived lookup tables (`power_app_types`, `flow_recurrence_types`) that the unified Power Platform admin feed cannot populate.
* `AddSentEmailTables` — adds `sent_emails`, `sent_email_recipients`, `email_addresses` for the new optional Sent Email Import feature. See [Database Schema → Email](Database%20Reporting%20and%20Operations%20Schema#email).
* `AddAuditEventsOperationIndex` — restores the missing `IX_operation_id` index on `audit_events.operation_id` for databases that went through the legacy `Audit Log Migration.sql` path.
* `AddAuditEventsOperationFK` — restores the missing `FK_audit_events_event_operations` foreign key. **This step scans the entire `audit_events` table and is the slowest part of the upgrade.** See [Audit Events FK Upgrade](Audit%20Events%20FK%20Upgrade) for timings and pre-upgrade recommendations.
* `RemoveDataverseTables` — defensive cleanup that drops `dataverse_entities` and `event_meta_dataverse` if present. Production (`main`) has never had these tables; this protects dev / test databases that applied an earlier version of `PowerPlatformAuditLogging`.

Both audit-event migrations are idempotent — re-running the upgrade is safe and will exit in seconds once the FK and index are in place.

### New features

* **Power Platform audit logging.** Power Apps launches and shares, Power Automate runs and shares, Power BI workspace/report/dashboard views, and Copilot Studio bot interactions are now imported. Works against both the legacy `PowerApps`/`MicrosoftFlow` workloads and the new unified `PowerPlatform` admin activity feed (`RecordType=256`). No new Microsoft 365 or Graph permissions are required — uses the existing `ActivityFeed.Read`. A new Power Platform report is included. **Prerequisite:** Microsoft Purview tenant audit must be on (usually default), and per-environment auditing must be turned on for each Power Apps / Power Automate / Copilot Studio environment to monitor. See [Prerequisites → Power Platform auditing must be turned on](Runtime%20Permissions#power-platform-auditing-must-be-turned-on) for the checklist and Microsoft Learn links.
* **Sent Email Import (optional).** A new opt-in importer reads each user's `sentitems` folder via Microsoft Graph and stores subject, send date, recipients, and (when Cognitive Services is enabled) a positive-sentiment score. Requires the `Mail.Read` Graph application permission and is **disabled by default** — enable by adding `SentEmails=True` to the `ImportJobSettings` app setting.
* **Cognitive Services RBAC fallback.** The Azure AI Language client now automatically falls back from key-based to RBAC (managed identity / service principal) authentication when the resource has `disableLocalAuth=true` or returns `AuthenticationTypeDisabled`. No configuration change required for existing deployments.

### Installer changes

* **SharePoint sign-in moved to your default browser.** The installer used to open an embedded Internet Explorer window and authenticate to SharePoint with cookies (via the legacy `OfficeDevPnP.Core` library). It now opens your **default web browser** and signs in with OAuth, so **MFA, Conditional Access, passkeys and FIDO2 work** — the long-standing `IdcrlException: The sign-in name or password does not match one in the Microsoft account system` failure on MFA-enabled accounts is gone. You also sign in **once per install** instead of once per site collection.
  * **Nothing new to register.** Sign-in uses Microsoft's built-in *SharePoint Online Management Shell* application, so there is no third Entra ID app registration to create. A new optional **Sign-in app ID** field on the SharePoint tab lets tenants that block that application supply their own public-client app instead — see [Optional: use your own Entra ID app registration](Legacy%20SPO%20Web%20Setup#optional-use-your-own-entra-id-app-registration).
  * **Only affects SharePoint web tracking.** If "Track web traffic" is off, the SharePoint tab is hidden, no sign-in is requested and none of this applies.
  * **Admin action:** none for existing deployments. Already-tracked sites keep working and nothing needs re-running. If the installer machine is locked down, allow outbound HTTPS to `login.microsoftonline.com` and loopback (`http://localhost`) connections — see [Prerequisites → Network & firewall rules](Prerequisites#network--firewall-rules).
  * **Config schema is now `2.2.0`** (additive): `SharePointConfig.AuthClientId` and `SharePointConfig.AuthTenantId`. Existing configuration files load unchanged.
  * Previous behaviour and the legacy PowerShell tracker scripts are preserved on [Legacy SPO web setup](Legacy%20SPO%20Web%20Setup).
* **Service Bus is now optional.** A new "Enable" checkbox in the installer lets admins skip provisioning the Service Bus namespace and queue. Service Bus is only needed for the Teams calls import (`CallQueueProcessor` / `CallRecordWebhookController`); the installer blocks enabling `Calls` import when Service Bus is disabled, the runtime logs a critical error and skips the call queue if Service Bus is missing while calls are enabled, and `CallRecordWebhookController` returns HTTP 503 with a clear message. Defaults to enabled for back-compat.
* **Public-access-aware firewall / VNet handling.** When public network access is disabled on SQL Server or Redis, the installer now skips the firewall-rule tasks instead of failing with `DenyPublicEndpointEnabled`. When VNet is enabled with public access disabled and Graph usage report runbooks are configured, the installer warns that a Hybrid Worker VM is required so runbooks can reach SQL / Storage / Key Vault via private endpoints.

### Fixes

* **License import duplicate-key fix.** `UserLicenseProcessor` now deduplicates by `(LicenseType.Name, userId)` before inserting `UserLicenseTypeLookup` rows. Multiple SKU part numbers (e.g. `RIGHTSMANAGEMENT` and `RIGHTSMANAGEMENT_CE`) can map to the same display-name license type, which previously caused `IX_license_type_id_user_id` unique-index violations.
* **User import delta token is committed only after success.** `GraphUserLoader` now buffers the Graph users `@odata.deltaLink` during the import and only persists it after the entire user import (insert + metadata + licenses) completes. Previously, a failure mid-import could leave the delta token advanced past unprocessed users, causing licence-count drift on subsequent runs.
* **Power BI workspace dedupe in merge SQL.** `insert_power_bi_events_from_staging_table.sql` now groups by key before merging so two events that reference the same workspace ID with different names no longer cause a unique-key violation.
* **SharePoint org-URL filter scoping.** The `org_urls` filter is now only applied to SharePoint events, not to all workloads as before. This previously dropped legitimate non-SharePoint events for tenants with restrictive `org_urls` lists.
* **SentEmail FK cascade fix.** Resolved multiple cascade paths on the `SentEmail` → `EmailAddress` relationship that would otherwise have blocked migration creation.

### Code maintenance

* **Dependency housekeeping.** The SharePoint client library (CSOM) has been replaced with direct SharePoint REST calls, and the deprecated Azure AD Graph, ADAL and legacy Azure REST client packages have been removed — none of them had any code behind them. NuGet packages are updated to their latest versions and all assembly binding redirects regenerated from the built output. **No admin action and no configuration change** — the installer behaves identically, it just ships considerably fewer files (eleven SharePoint assemblies dropped from the installer, nine from the website, which never used them).

### Behavioural change to review before upgrading

* **All `[ImportProp]` flags now default to `false` (opt-in model).** A fresh install with no `ImportJobSettings` app setting will now import nothing rather than everything. **Existing installs are unaffected** because the installer writes the full settings string (e.g. `Calls=True;GraphUsersMetadata=True;...`) to App Service appsettings, and the parser correctly honours both `=True` and `=False` tokens. If you have a hand-maintained deployment where `ImportJobSettings` is empty / missing and you rely on the previous "import everything" default, you must now populate the app setting explicitly before upgrading.

### Component versions

* Build: 1604
* SPOInsights ModernUI: (unchanged)
* AI Tracker: (unchanged)

---
