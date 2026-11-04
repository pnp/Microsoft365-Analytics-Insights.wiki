If you are deploying the solution mainly to use the **Copilot Adoption** page, you do not need to grant every permission in the full [prerequisites list](Prerequisites#permissions). That list covers all workloads and optional features. This page separates the small baseline for Copilot Adoption from permissions that add optional data.

These Microsoft 365 API permissions belong on the solution's **runtime app registration** and require administrator consent.

## Minimum for the core Copilot Adoption data

| API | Application permission | Why it is needed |
|---|---|---|
| Office 365 Management APIs | `ActivityFeed.Read` | Reads the audit feed, including Copilot `Audit.General` events. These events provide the core interaction history used to analyse licensed and unlicensed Copilot use. |
| Microsoft Graph | `User.Read.All` | Imports user identities and metadata so audit events can be matched to people and the page can classify and segment users. |

In the installer's **Workloads** section, tick **Copilot interactions** (the `Copilot` import, which subscribes the importer to the `Audit.General` feed) and **User Entra ID extended metadata** (the `GraphUsersMetadata` user import, which supplies identities and licences). You don't need **Audit data (SharePoint)** (`ActivityLog`): it only subscribes to SharePoint audit events and brings in no Copilot data. See [Copilot analytics → Data source](Copilot#data-source).

Without the audit-feed permission, Copilot interaction data is not collected. Without user-directory access, the tool cannot reliably match activity to the people and licence population it analyses.

> **What Test Configuration checks.** With **User Entra ID extended metadata** ticked, the installer's **Test Configuration** reports an error for each of `User.Read.All`, `Directory.Read.All` and `Organization.Read.All` that the runtime app doesn't hold, so grant all three if you want a clean test. The import itself reads people with `User.Read.All`, and group members (only when you [limit imports to Entra groups](Importer%20Tuning%20Reference#restricting-imports-to-entra-groups-usergroupsfilter)) with `Group.Read.All`, so whether to grant the broader `Directory.Read.All` is your decision. `Organization.Read.All` is covered next.

The standard user import also reads the tenant's subscribed SKU list to classify licences and count the seats you have bought. `Organization.Read.All` allows that efficient tenant-wide lookup. It isn't strictly required at runtime, but without it:

- licence lookups fall back to one Graph call per user with `User.Read.All`, which is much slower, especially in large tenants;
- the page still counts assigned seats, but shows **purchased and unassigned** Copilot seats as **Unknown** rather than zero, with the warning *"Purchased and unassigned Copilot seats are unknown …"*.

**For a production deployment, grant `Organization.Read.All`.**

**For the full page, also tick Usage reports.** In the installer's **Workloads** section, **Usage reports (Teams, OneDrive, SharePoint, Yammer, Outlook)** imports the Microsoft 365 usage reports (the `GraphUsageReports` import, which needs `Reports.Read.All`; see the next table). **Licence opportunities** uses them to find heavy Microsoft 365 users who don't have a licence, and the **Cowork** tab uses them to predict readiness. Without them, licence candidates are ranked only on unlicensed Copilot Chat use, and nobody can be identified as a Cowork candidate.

## Add these only for the corresponding optional data

| API | Application permission | Add it when... | If not granted |
|---|---|---|---|
| Microsoft Graph | `Reports.Read.All` | You tick **Usage reports** (`GraphUsageReports`, recommended above) or enable `GraphCopilotUsageReports`. These import the Microsoft 365 usage reports that Licence opportunities and Cowork readiness use, and Microsoft's official Copilot usage reports. | These report imports are unavailable; audit-derived Copilot interaction analysis still works. `GraphCopilotUsageReports` is off by default, and Microsoft's Copilot usage-report endpoints are available in the global cloud only. |
| Microsoft Graph | `Sites.Read.All` | You want SharePoint file metadata resolved for Copilot audit events. | File-level enrichment may be incomplete; the audit events themselves can still be imported. |
| Microsoft Graph | `OnlineMeetings.Read.All` | You want meeting details resolved for Copilot audit events. This also requires a Teams application access policy for the app. | Meeting details are skipped; core Copilot Adoption analysis still works. |
| Microsoft Graph | `AiEnterpriseInteraction.Read.All` | You separately enable `CopilotInteractionHistory` to import prompt-derived interaction statistics. This is not required by the Copilot Adoption page and is not granted by the installer. | The separate interaction-history import is unavailable. |

`Group.Read.All` is not needed for the core Copilot Adoption page. It is needed by other features, such as resolving groups used to scope the optional interaction-history import. Other permissions in [Prerequisites](Prerequisites#permissions) apply to other workloads or features and are not part of this Copilot Adoption baseline.

## Who can view the results

The API permissions above control what the **runtime app** can import; they do not grant people access to the portal.

- Any signed-in portal user can view aggregate Copilot Adoption results.
- To view identifiable per-user information or its exports, assign the user the `Portal.SeePII` app role on the runtime app registration.
- `Portal.Administration` is not required to use the Copilot Adoption page.

These are separate from the installer's Azure RBAC permissions and the runtime app's Azure data-plane roles, which are still required to deploy and operate the solution. See [Prerequisites](Prerequisites#permissions) for the complete deployment requirements.

## Related guidance

- [Copilot Adoption tool](Copilot%20Adoption%20Tool) — what the page measures and its data sources.
- [Copilot analytics](Copilot) — Copilot event collection, Microsoft usage reports, and optional interaction history.
- [Full permissions list](Prerequisites#permissions) — permissions for every supported workload.
