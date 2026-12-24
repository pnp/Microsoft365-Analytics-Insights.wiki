<a id="guide-topics"></a>
**In this section:** [Create roles](#step-1-create-the-app-roles) · [Assign roles](#step-2-assign-the-roles) · [Check access](#step-3-check-access) · [Copilot conversations](#copilot-conversations) · [Advanced](#advanced) · [Troubleshooting](Portal%20Permission%20Verification#troubleshooting)

Use **Microsoft Entra ID**, not the portal's Administration area. You'll see the **same runtime app name in two places**:

1. **App registrations → App roles** is where you **create** each role once.
2. **Enterprise apps → Users and groups** is where you **assign** a role to a person or group.

**Roles already created?** Go straight to [Step 2](#step-2-assign-the-roles). If you're adding Copilot conversations to an existing installation, create **only the missing role** first.

## Which role does this person need?

**Just reading totals and trends?** A person who can sign in needs **none** of these roles for aggregate reports. [Limiting who can sign in](Portal%20Permission%20Verification#restrict-who-can-sign-in) is a separate decision.

Use this table to fill in the form in Step 1. Each row is a **separate** role.

| What the person needs (suggested **Description**) | **Display name** in Entra | **Value** to copy exactly |
|---|---|---|
| Use the Administration area of the portal. | Portal Administration | `Portal.Administration` |
| See individual people in reports and exports. | Portal See PII | `Portal.SeePII` |
| Read retained Copilot prompts, responses and summaries. | Portal Conversation Content | `Portal.ConversationContent` |

For example, someone checking **Service health** needs only **Portal Administration**. An analyst reviewing named licence holders needs only **Portal See PII** (personally identifiable information). Even with both roles, they can't read Copilot conversations.

> **Copilot conversations:** assign **Portal Conversation Content** only to approved readers. It does **not** turn on capture. Add **Portal See PII** only if the reader also needs sign-in names or to search by person. Even without names, the text itself can identify people. [Before granting access](#copilot-conversations)

## Before you start

- **Check your Entra access.** A **Cloud Application Administrator** or **Application Administrator** can do both steps. An owner can manage the object they own: the registration for Step 1, the enterprise application for Step 2. These can have different owners. A **User Administrator** can also [assign roles in Step 2](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal#prerequisites).
- **Find the runtime client ID.** In the Azure portal, open the portal's **App Service → Environment variables → App settings** and look for `ClientID`. The portal also shows it as **Application ID** on *You do not have access to this page*. Not deployed yet? Use the client ID you recorded for the [runtime app](App%20Registrations%20Setup#create-runtime-application), **not** the installer app.
- **Check role enforcement is on** (the default). If you see *Role checks are switched off*, [review that setting first](Portal%20Permission%20Verification#switching-enforcement-off-temporarily).

The installer doesn't create or assign roles, even for the person who installed the solution. You don't need to change **API permissions** or grant admin consent to create or assign these roles.

The screenshots show a Contoso example. Use **your** app name. Grey blocks hide account details and IDs. The numbers match the instructions above each picture.

## Step 1: create the app roles

### Find the runtime app

1. In the [Microsoft Entra admin center](https://entra.microsoft.com), check you're in the right directory. Open **Entra ID → App registrations**.
2. Select **All applications**, not just **Owned applications**. Search for the runtime app by name or client ID.
3. Open the matching registration. In the example it's *Contoso Analytics - Runtime (guide)*.
4. On **Overview**, compare **Application (client) ID** with the ID you found above. **Stop if they differ.** Don't compare the Object ID or Directory (tenant) ID.

![App registrations, All applications, the Contoso runtime search result and the Application (client) ID to compare with ClientID.](media/screenshots/portal-roles-find-runtime.png)

### Fill in one form per role

1. Under **Manage**, open **App roles**. If a role already has the right **Value**, don't create it again.
2. Select **Create app role**. Enter the **Display name** from the [role table](#which-role-does-this-person-need).
3. For **Allowed member types**, select **Users/Groups**. **Applications** alone won't let you assign people.
4. Paste the **Value**, including the dot and no spaces. Enter a **Description**. The example shows `Portal.Administration`.
5. Leave **Do you want to enable this app role?** ticked.
6. Select **Apply**. Repeat for each missing role.

![Create app role: choose Users/Groups, enter Portal.Administration as the Value, keep the role enabled and select Apply.](media/screenshots/portal-roles-create.png)

**Check before moving on:** each role should show **Users/Groups** and **Enabled**. If Entra shortens a value with `…`, select the role's display name to check the full value. Creating roles has not given anyone access yet.

![The three enabled app roles. Opening the last row shows the full Value, Portal.ConversationContent.](media/screenshots/portal-roles-check-values.png)

## Step 2: assign the roles

### Open the matching enterprise application

1. Go back to the [runtime registration](#find-the-runtime-app) → **Overview**. Under **Essentials**, select the app name under **Managed application in local directory**, **not** the identical name under **Display name**.
2. Check the subtitle now says **Enterprise Application**. Under **Manage**, open **Users and groups**.
3. Select **Add user/group**.

![From the runtime registration follow Managed application in local directory, then select Users and groups and Add user/group.](media/screenshots/portal-roles-enterprise.png)

Can't see the link? Go to **Entra ID → Enterprise apps → All applications**. Find the app and match its **Application ID** to the registration's **Application (client) ID**. The two **Object IDs** are different.

### Choose the person or group

1. On **Add Assignment**, click **None Selected** under **Users and groups** (the first link).
2. Search for the group or the person's sign-in name (UPN). If a display name isn't found, try the start of the UPN.
3. Check the account or group, not just the display name, then tick the correct row.
4. Click **Select** at the bottom of the picker. This takes you back to **Add Assignment**.

![The first None Selected opens the people picker. Search, tick the intended account and click Select.](media/screenshots/portal-roles-choose-user.png)

Group assignment needs **Microsoft Entra ID P1 or P2**. Only **direct** members receive the role, not members of nested groups. You can assign a user directly instead.

### Choose one role and save

Click **None Selected** under **Select a role** (the second link).

1. Choose the role by its **display name**. The example gives an operator **Portal Administration**.
2. Check **Selected Role**, then click **Select**.
3. Back on **Add Assignment**, check the number of people or groups and the role. If you see only **Default Access**, [check the role definitions](#fill-in-one-form-per-role) before continuing.
4. Select **Assign**. **Select** alone doesn't save the assignment.

![Select Portal Administration and confirm with Select. Back on Add Assignment, check the user count and role, then select Assign.](media/screenshots/portal-roles-assign.png)

> **Need another role for the same person?** Use **Add user/group** again, choose the same person and select the other role. **Edit assignment replaces the selected role** instead of adding one.

## Step 3: check access

In **Users and groups**, select **Refresh**. Allow a few minutes for changes to appear. Scroll **right** to see **Role assigned** (try **Shift** + mouse wheel or zoom out).

Expect **one row per assignment**. Here the same person was given Administration and then See PII. Both rows are present; **Conversation Content was not assigned**. For a group assignment, look for the group, then check the person's direct membership.

![One person appears twice in Users and groups. Role assigned shows Portal Administration on one row and Portal See PII on the other.](media/screenshots/portal-roles-verify.png)

Ask the person to select **Sign out** in the portal header, then sign back in. Refreshing a portal tab isn't a new sign-in. Check **only** the access you intended:

| Assigned | What to check in the portal |
|---|---|
| None of the three | **Insights** opens with aggregate reports. No Administration area, named people lists or Copilot conversations. |
| Administration | **Administration → Service → Service health** opens. This alone doesn't show named reports. |
| See PII | **Insights → Apps & licences → Licence activity** offers the **People** tab. This alone doesn't open Administration. |
| Conversation Content | **Insights → Copilot → Copilot conversations** opens. Check **What this deployment keeps** without searching anyone's messages. Selecting a person also needs See PII. |

If the result differs, [check the permissions the portal received](Portal%20Permission%20Verification#check-what-someone-holds) or [look up the symptom](Portal%20Permission%20Verification#troubleshooting). If it matches, setup is complete.

---

## Advanced

[Restrict sign-in](Portal%20Permission%20Verification#restrict-who-can-sign-in) · [Remove access](#when-a-change-takes-effect) · [Azure CLI](#create-roles-with-azure-cli) · [Permission reference](#what-each-permission-unlocks) · [Privacy limits](Portal%20Permission%20Verification#what-this-does-and-does-not-protect)

### Copilot conversations

Since [Stable 1867](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1867), `Portal.ConversationContent` lets a reader see **retained** prompts, responses and response summaries. Treat it as access to message content, not another reporting role:

- **Scope:** the global [report filter](Report%20Filter) does **not** limit conversation searches. Don't grant the role on the assumption that a manager can only read their team's messages.
- **Names:** without `Portal.SeePII`, the portal uses labels instead of sign-in names and doesn't let the reader select a person. It doesn't redact names or other personal information **inside** messages.
- **Capture:** for the [interaction history import](Copilot%20Reports%20and%20Prompt%20History#copilot-ai-interaction-history-prompt-history), the installer configuration has separate settings for full prompts and responses (`ConversationContent.FullCaptureEnabled`) and model-generated response summaries (`ConversationContent.SummariesEnabled`). Both are off by default. Neither the role nor a search starts collection.
- **Retention:** turning capture off doesn't remove earlier messages. Check **What this deployment keeps** for the capture dates and retention period before interpreting empty results.
- **Audit:** from Stable 1871, readers do not enter a reason and reads write no new product access-audit records. Historical records are still subject to their existing retention. See [SQL roles and independent auditing](Copilot%20Conversation%20Content#read-permissions-and-auditing).

### Managing access

- **Sign-in and permissions are different.** By default, directory accounts, including guests, can sign in subject to your tenant policies. To admit only selected readers, [require an assignment](Portal%20Permission%20Verification#restrict-who-can-sign-in). Plan for aggregate-only readers first.
- **One registration, one set of assignments.** If test and production sign in with the same runtime registration in the same directory, both use the same assignments. Use separate registrations for separate audiences.
- **Groups:** a person can receive different roles from different groups or a mixture of direct and group assignments. Check all sources. See [Microsoft's assignment and licensing guidance](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal).
- **Upgrades:** Administration and See PII have been enforced by default since Stable 1846. Assign roles before upgrading. If `EnforcePortalRoles` is `false`, [review the exposure before upgrading](Portal%20Permission%20Verification#switching-enforcement-off-temporarily), especially where conversations are kept.

### When a change takes effect

The portal reads app roles at sign-in. An open session can keep its previous permissions until it expires (typically about an hour). Sign out and back in after an addition **or** a removal.

To withdraw one role, open **Users and groups**, tick just the row with that **Role assigned**, then select **Remove assignment**. If access comes from a group, review membership first: removing the group's assignment affects all its members. [Disabling a role doesn't revoke existing assignments](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps).

If **Edit assignment** replaced a role, look in the enterprise application's **Audit logs** for *Remove app role assignment from user* and *Add app role assignment grant to user*. Compare **Modified Properties** for the old and new roles. Restore the missing one using **Add user/group**.

### What each permission unlocks

The server checks each protected request, including direct links and exports. It reads the **Value** in the sign-in's `roles` claim, not the display name or description. Case is ignored, but a misspelt value grants nothing. A refused request normally returns `403 portalPermissionRequired`.

**Aggregate insights** include overview counts, reports, adoption and usage trends, and department or country breakdowns, subject to the [small-group rules](#small-groups-withheld-from-readers-without-see-pii). The service-health snapshot on the Insights overview requires Administration.

**Administration** (`Portal.Administration`) unlocks the **Administration** area:

| Group | Pages |
|---|---|
| **Service** | Service health, Service configuration, Install log, Profiling |
| **Connections** | Teams permissions (including **Connect to Microsoft Teams**), [Copilot Studio billing connection](Agent%20Costs%20Billing%20Connection), [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection) |
| **Users & scope** | User import, User scope (including its purge), User organisations, User data lookup |
| **Copilot & reporting** | [Report filter](Report%20Filter), [Copilot Adoption settings](Copilot%20Adoption%20Settings), [Copilot investment assumptions](Copilot%20Investment%20Assumptions) (since Stable 1857, [PR #787](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/787)), [Leadership group](Copilot%20Adoption%20Leadership%20Comparison), [Prompt categories](Prompt%20Categories), [Copilot audit backfill](Copilot%20Backfill#backfilling-older-copilot-history-preview), [Agent 365 catalogue](Agent%20365%20Package%20Catalog) |

Operators can switch on **prompt categorisation**, which sends prompts to your Azure AI Foundry model, and connect the accounts that read billing data: a billing administrator for Copilot Studio and a reader for Copilot credit history. Administration grants no permission in Microsoft Graph or other source APIs. Each connection needs its own sign-in and consent.

**Administration and See PII together** are required for User data lookup (including [licence diagnostics](User%20Licence%20Diagnostics)), editing the report filter and, since Stable 1852, bypassing it. Stable 1850 allowed Administration alone to bypass it. Neither permission grants [Copilot conversation access](#copilot-conversations).

**See PII** (`Portal.SeePII`) unlocks identifiable people in reports:

| Page | What needs See PII |
|---|---|
| Copilot Adoption | The **Licensed users** tab, including its detail of the time already saved by seat holders (the headline card still shows that estimate, without a link to the tab); the people lists for licence opportunities and Cowork readiness; their CSV exports; the *Direct manager* breakdown; the page-wide user filter; the per-person sheets of the Excel report. **Since Stable 1875** ([PR #1094](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1094)): also the department, country and email domain values offered in the page's filters |
| Copilot Adoption → Agents | **Heaviest agent users**, a targeted named ranking for licence/advocate review; not a general employee-performance score |
| Licence activity | The **People** tab (ranking, search and paging) and the people in its Excel export |
| Activity analysis | Every filter (people, licence and activity range), because any of them can narrow the figures to one person; a department's people; and **Top people**, the champions |
| Teams Explorer | Named lists (top meeting organisers and attendees, champions, dormant users) and the people sections of its export |
| Prompt insights (since Stable 1875) | The prompt phrase word cloud and detected-language ranking, regardless of population or reporting period |
| DLP impact | The table of people affected. **Since Stable 1875** ([PR #1095](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1095)): also the list of policies under each agent |
| Agent costs | **Who is spending the credits** (Stable 1852-1861 only; removed with the usage reports import, because no supported Microsoft API reports Copilot Studio credits per person any more) |
| Copilot investment (since Stable 1857) | The **People** tab and a person's detail, the user filter, grouping by manager or a custom attribute, and the **People** sheet of the Excel report. Saving the [assumptions](Copilot%20Investment%20Assumptions) needs **Administration** instead, and Administration does not include See PII |
| Copilot spend (since Stable 1857) | The **People** tab and a person's detail, the user filter, grouping by manager, individual amounts in the spread, and the per-person sheets of the Excel report |
| Copilot conversations | Sign-in names and the person filter. The page itself needs **Conversation Content** |
| User data lookup and Report filter | Both pages also require **Administration** |

Without See PII those parts are hidden: Copilot Adoption's **Licensed users** tab and Licence activity's **People** tab disappear, and other sections say *"Individual details are hidden"*. A user filter needs See PII even when it only narrows aggregate figures, because a narrow filter can single out a handful of people.

Since Stable 1859, Licence activity's department and country filters and the choice of which licence types Copilot Adoption counts as Copilot seats also need See PII, even for Administration holders.

The same reasoning applies to the [report filter](Report%20Filter) an administrator sets for everyone. A reader without See PII never sees the sign-in names it uses, and their reports are refused while it leaves them fewer than five people. See [Report filter → Readers without See PII](Report%20Filter#readers-without-see-pii).

### Small groups withheld from readers without See PII

**Since [Stable build 1860](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1860)**, most reports withhold figures about one to four people from readers without See PII. This includes [Activity analysis](Activity%20Analysis), Teams Explorer, Web activity, Agent costs, the Copilot agents, Office apps and Prompt insights reports, DLP impact, Copilot spend, Copilot investment, Copilot Adoption and Licence activity. Some reports started doing this earlier.

- **Small groups aren't shown separately.** For example, Licence activity and Teams Explorer can combine them into one row.
- **A dash means withheld, not zero.** A withheld figure shows as a dash or as **Withheld**, with the reason, and each page says when it has left something out.
- **Totals can't give a hidden row back.** When a row is left out of a list, the smallest row still shown is usually left out too; otherwise the total less the rows shown would reveal it. So these readers can see fewer rows, and lower totals, than a reader with See PII.
- **Exports and workbooks follow the same rules** as the page.
- **Some limits apply to everyone.** For example, Copilot Adoption leaves out segments of fewer than five seats even for readers with See PII. Granting See PII doesn't remove these limits.

**Since Stable 1875** ([PR #1128](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1128)): the same rule also covers figures about everyone in the report, not only the rows of a list. This applies to Reports, Activity analysis, Copilot Adoption, Copilot investment, Copilot spend, DLP impact, Web activity and Teams Explorer.

- **Totals, weeks, days, hours and distribution bands** with one to four people behind them are hidden. A larger one next to them can be hidden too, when it would give the first one away.
- **Activity analysis checks each metric separately.** A large department keeps its row, but the total for a metric is hidden when only one to four of its people had any of that activity.
- **Averages in Copilot Adoption**, such as prompts per active user, need at least five active people.
- **An agent used by one to four people** is still listed by name with its health verdict, but without figures.
- **How many people there are can still be shown**, even when it is one to four. For example, Copilot Adoption can say "3 habitual users", and Teams Explorer can say that 16 of 19 people used Teams. What those few people did is hidden.
- **If the portal can't count the people behind a figure**, it hides the figure and says so. Refresh the page to try again.
- **Expect many dashes on a very small tenant.** With around 20 active people, some weeks, most hours in the heatmaps and some totals can be blank. A longer period may include enough people.
- Readers with See PII, and portals with `EnforcePortalRoles=false`, see the same figures as before.

Tell report readers that a dash means withheld, not zero, and review who holds See PII. What each page leaves out is described with the page: [Teams Explorer](Portal%20Workload%20Reports#explore-teams), [Web activity](Portal%20Workload%20Reports#explore-sharepoint-web-activity), [the Copilot agents and Office apps reports](Portal%20Workload%20Reports#choose-the-page-and-source), [Prompt insights](Copilot%20Reports%20and%20Prompt%20History#what-it-powers), [Agent costs](Agent%20Costs#what-this-can-and-cannot-tell-you), [DLP impact](Copilot%20DLP%20and%20Governance#dlp-impact-on-copilot), [Copilot spend](Copilot%20Spend#what-the-page-withholds), [Copilot investment](Copilot%20Investment#what-the-page-withholds), [Copilot Adoption](Copilot%20Adoption%20Interpretation#when-a-figure-is-blank) and [Licence activity](Licence%20Activity#prerequisites-and-access).

**Known gaps.** Up to Stable 1871, a few combinations were open, tracked in [#844](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/844): comparing the same figure across report windows that all end today; tenants with only a few Copilot consumers; very small Copilot investment views; and, on DLP impact, a policy's figures compared with its rows under each agent, when every match for that policy came through an agent. **Since Stable 1875** ([PR #1128](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1128)), the last three of these are closed. Comparing report windows stays possible, as described below.

**What the rule does not promise.** It stops a reader from seeing a small group's figure, or getting it by simple subtraction inside one report. Someone who combines several reports, or who already knows the people, can sometimes still narrow a figure down to a few of them:

- **Two periods of the same report can be compared.** Periods such as 28 and 90 days both end today, so one less the other gives what happened in the days between, even if only a few people were active then. It doesn't say who they were.
- **A figure inside a larger row can be about fewer people than the row.** For example, a page's average load time covers only the visits that reported one.
- **Two lists of the same thing can differ.** A site with one page, or a country with one city, has the same figures as that page or city.
- **Counts of what exists, or of what nobody did, stay visible.** Examples are the number of teams, licences without activity, and prompts without a sentiment score.
- **Copilot Studio billing per agent stays visible** when Microsoft gives no people count for it, even if few people used the agent.
- **Teams channel messages don't record who posted.** They are shown when the team has at least 5 members, even if only one or two of them post.

Give portal access only to people who may see aggregated figures about your staff, whatever their other roles.

### Create roles with Azure CLI

This is an alternative to **Step 1 only**, for Windows PowerShell 5.1 or PowerShell 7. Sign in to Azure CLI in the correct directory and replace the placeholder with the **runtime application (client) ID**. The script adds missing definitions for all three roles. It doesn't assign anyone.

**Avoid concurrent edits:** [`az ad app update --app-roles`](https://learn.microsoft.com/en-us/cli/azure/ad/app#az-ad-app-update) replaces the entire list. Read and preserve existing roles, including their IDs, and omit the read-only `origin` property.

```powershell
$ErrorActionPreference = 'Stop'
$appId = '<runtime app client ID>'
$json = az ad app show --id $appId --query '{appId:appId,appRoles:appRoles}' -o json | Out-String
if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($json)) {
    throw 'Could not read existing app roles. Nothing will be replaced.'
}
$app = $json | ConvertFrom-Json
if ($app.appId -ne $appId -or $app.appRoles -isnot [array]) {
    throw 'Unexpected application ID or role list. Nothing will be replaced.'
}
$existing = @($app.appRoles | Select-Object -Property * -ExcludeProperty origin)
$wanted = @(
    [ordered]@{ allowedMemberTypes = @('User'); displayName = 'Portal Administration'; value = 'Portal.Administration'
        description = 'Use the Administration area of the portal.'; id = (New-Guid).Guid; isEnabled = $true },
    [ordered]@{ allowedMemberTypes = @('User'); displayName = 'Portal See PII'; value = 'Portal.SeePII'
        description = 'See individual people in reports and exports.'; id = (New-Guid).Guid; isEnabled = $true },
    [ordered]@{ allowedMemberTypes = @('User'); displayName = 'Portal Conversation Content'; value = 'Portal.ConversationContent'
        description = 'Read retained Copilot prompts, responses and summaries.'; id = (New-Guid).Guid; isEnabled = $true }
)
$missing = @($wanted | Where-Object { $_.value -notin $existing.value })
if ($missing.Count -gt 0) {
    $file = New-TemporaryFile
    try {
        $roles = ConvertTo-Json -InputObject ($existing + $missing) -Depth 5
        [IO.File]::WriteAllText($file.FullName, $roles, [Text.UTF8Encoding]::new($false))
        az ad app update --id $appId --app-roles "@$($file.FullName)"
        if ($LASTEXITCODE -ne 0) { throw 'App-role update failed. Check the registration.' }
    } finally {
        Remove-Item -LiteralPath $file.FullName
    }
}
```

Existing roles with matching values are left alone. Check **Users/Groups** and **Enabled** in Entra, then [assign the roles](#step-2-assign-the-roles).

### Teams deep analytics permissions (moved)

<a id="teams-deep-analytics-delegated-graph-permissions"></a><a id="connect-and-authorise-teams"></a>
Teams deep analytics also needs two [delegated Microsoft Graph permissions](Portal%20Permission%20Verification#teams-deep-analytics-delegated-graph-permissions). See [Add the permissions](Portal%20Permission%20Verification#add-the-permissions) and [Connect and authorise Teams](Portal%20Permission%20Verification#connect-and-authorise-teams).
