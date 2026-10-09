Who can use the web portal, and what they can see there, is decided in Microsoft Entra ID on the **runtime** app registration — the one the portal signs in with. Three settings work together:

| Layer | Decides | Configured on | Until you change it |
|---|---|---|---|
| **Sign-in** | Who can open the portal at all. Everyone who signs in sees the aggregate insights. | The enterprise application's **Assignment required?** property | Every account in your directory, guests included |
| **Administration** permission | Who can use the **Administration** area | App role `Portal.Administration` | Nobody |
| **See PII** permission | Who can see data about identifiable people | App role `Portal.SeePII` | Nobody |

The two permissions are independent: **Administration does not include See PII**, so the service can be run by someone who never sees data about an individual. The web app enforces both on every request; hiding a control in the browser is not the security boundary.

Separately, and only if you use it, Teams deep analytics needs two *delegated* Microsoft Graph permissions. See [Teams deep analytics: delegated Graph permissions](#teams-deep-analytics-delegated-graph-permissions).

> **Upgrading to Stable build 1846 or later?** The roles are enforced from that build, and nobody holds them until you assign them — including whoever runs the installer. Until you do, everyone who signs in still sees the aggregate insights, but the Administration area and per-person detail are hidden, and the APIs behind them answer `403 portalPermissionRequired`. Create and assign the roles before you upgrade, or [switch enforcement off](#switching-enforcement-off-temporarily) for the changeover.

## What each permission unlocks

**With neither permission**, a signed-in user sees the **Insights** area's aggregate figures: overview counts, reports, adoption and usage trends, and department or country breakdowns. The service-health snapshot on the Insights overview is part of the administrative side, so only holders of Administration see it.

**Administration** (`Portal.Administration`) unlocks the **Administration** area: Service health, Install log, Profiling, Teams permissions (including **Connect to Microsoft Teams**), User organisations, User import, User scope (including its purge), [Copilot audit backfill](Copilot#backfilling-older-copilot-history-preview) and Service configuration. Two pages in that area need See PII as well: User data lookup, because it is about one person, and [Report filter](Report%20Filter), because its value picker lists people.

> **Upcoming release permission change:** bypassing the global report filter also requires **Administration AND See PII**. Neither permission alone is sufficient, and direct exports/API calls follow the same check. Stable build 1850 permits Administration alone to bypass it; upgrading tightens that permission without changing role assignments.

**See PII** (`Portal.SeePII`) unlocks data about identifiable people wherever it appears:

| Page | What needs See PII |
|---|---|
| Copilot Adoption | The **Licensed users** tab, including its detail of the time already saved by seat holders (the headline card still shows that estimate, without a link to the tab); the people lists for licence opportunities and Cowork readiness; their CSV exports; the *Direct manager* breakdown; the page-wide user filter; the per-person sheets of the Excel report |
| Copilot Adoption → Agents | **Heaviest agent users**, a targeted named ranking for licence/advocate review; not a general employee-performance score |
| Licence activity | The **People** tab (ranking, search and paging) and the people in its Excel export |
| Teams Explorer | Named lists (top meeting organisers and attendees, champions, dormant users) and the people sections of its export |
| DLP impact | The table of people affected |
| Agent costs | **Who is spending the credits** |
| User data lookup (Administration area) | The whole page. It needs **both** permissions |
| Report filter (Administration area) | The whole page. It needs **both** permissions |

Without See PII those parts are hidden: Copilot Adoption's **Licensed users** tab and Licence activity's **People** tab disappear, and other sections say *"Individual details are hidden"* in their place. The aggregate figures on the same page are unaffected. The user filter needs See PII even though it only narrows aggregate figures, because a narrow enough filter can single out a handful of people.

The same reasoning applies to the [report filter](Report%20Filter) an administrator sets for everyone. A reader without See PII never sees the sign-in names it uses, and their reports are refused while it leaves them fewer than five people. See [Report filter → Readers without See PII](Report%20Filter#readers-without-see-pii).

## Before you start

- **Entra roles:** creating app roles needs **Cloud Application Administrator** or **Application Administrator**, or ownership of the runtime app registration. Assigning them needs the same roles, or ownership of the enterprise application.
- **Which app registration:** the runtime app registration's **Application (client) ID** is the web app's `ClientID` app setting. The portal also shows it on its *"You do not have access to this page"* message.
- **The installer neither creates nor assigns these roles.** They are app roles, not API permissions, so they need no admin consent.

## Step 1: create the app roles

1. In the [Microsoft Entra admin center](https://entra.microsoft.com), go to **Entra ID** → **App registrations** and open the **runtime** app registration.
2. Select **App roles** → **Create app role**, fill in the first role below and select **Apply**. Repeat for the second.

   | Field | Administration role | See PII role |
   |---|---|---|
   | **Display name** | `Portal Administration` | `Portal See PII` |
   | **Allowed member types** | **Users/Groups** | **Users/Groups** |
   | **Value** | `Portal.Administration` | `Portal.SeePII` |
   | **Description** | Use the Administration area of the Microsoft 365 Advanced Analytics portal. | See data about individual people in the Microsoft 365 Advanced Analytics portal. |
   | **Do you want to enable this app role?** | Ticked | Ticked |

Things to get right:

- **The Value is the only field the portal reads.** It must be `Portal.Administration` or `Portal.SeePII`. Letter case is ignored, but spelling is not: a misspelt value grants nothing and reports no error. The display name and description are labels you can change.
- **Allowed member types must include Users/Groups.** A role limited to *Applications* can't be assigned to people.
- **Roles belong to the app registration.** Every deployment that signs in with the same runtime app registration (a test site and a production site, say) shares the same assignments. Use a separate runtime app registration if different people must run each one.

**Or with the Azure CLI**, in Windows PowerShell 5.1 or PowerShell 7. This adds the two roles and keeps any roles the app already has:

```powershell
$ErrorActionPreference = 'Stop'
$appId = '<runtime app client ID>'
# ForEach-Object unrolls the array the same way in both PowerShell editions. origin is read-only in
# Microsoft Graph, so it is left out of what is sent back.
$roleJson = az ad app show --id $appId --query appRoles -o json | Out-String
if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($roleJson)) {
    throw 'Could not read existing app roles. Nothing will be replaced.'
}
$existing = @($roleJson | ConvertFrom-Json |
    ForEach-Object { $_ } | Select-Object -Property * -ExcludeProperty origin)
$wanted = @(
    [ordered]@{ allowedMemberTypes = @('User'); displayName = 'Portal Administration'; value = 'Portal.Administration'
        description = 'Use the Administration area of the Microsoft 365 Advanced Analytics portal.'; id = (New-Guid).Guid; isEnabled = $true },
    [ordered]@{ allowedMemberTypes = @('User'); displayName = 'Portal See PII'; value = 'Portal.SeePII'
        description = 'See data about individual people in the Microsoft 365 Advanced Analytics portal.'; id = (New-Guid).Guid; isEnabled = $true }
)
$roles = @($existing) + @($wanted | Where-Object { $_.value -notin @($existing | ForEach-Object { $_.value }) })
$file = New-TemporaryFile
try {
    [IO.File]::WriteAllText($file.FullName, (ConvertTo-Json -InputObject $roles -Depth 5),
        [Text.UTF8Encoding]::new($false))
    az ad app update --id $appId --app-roles "@$($file.FullName)"
    if ($LASTEXITCODE -ne 0) { throw 'App-role update failed; verify the current assignments.' }
} finally {
    Remove-Item $file -ErrorAction SilentlyContinue
}
```

`--app-roles` **replaces the whole list**, so the script refuses to proceed after a failed native CLI read. Running it again preserves existing values; check for an enabled User/Group role with the exact Value. Avoid concurrent app-role editors, then verify the result before assigning people.

## Step 2: assign the roles

Assignments are made on the app's **enterprise application** (its service principal), not on the app registration.

1. On the runtime app registration's **Overview**, select the link next to **Managed application in local directory**. Alternatively, go to **Entra ID** → **Enterprise apps** → **All applications** and search for it by name or Application ID.
2. Select **Users and groups** → **Add user/group**.
3. Under **Users and groups**, select **None Selected**, choose the people or groups, then **Select**. If someone doesn't come up when you search by name, search for the start of their sign-in name (UPN) instead.
4. Under **Select a role**, choose **Portal Administration** or **Portal See PII**, then **Assign**.

One assignment carries one role. To give someone both permissions, repeat steps 2–4 for the same person and choose the other role: they then appear twice in **Users and groups**, once for each role. Membership of two assigned groups works too.

- **Don't use Edit assignment to add a second role.** It *replaces* the role on the assignment you select, so the person loses the role they had. The application's **Audit logs** record each edit as *Remove app role assignment from user* and *Add app role assignment grant to user* in the same second, with the old and new role under **Modified Properties**.
- **Groups:** assigning a group needs Microsoft Entra ID P1 or P2, and only **direct** members receive the role — nested groups are not supported. See [Manage users and groups assignment to an application](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal).
- **Who gets what:** give Administration to the people who run the service. Give See PII only to people whose work needs named individuals, such as a licence reclaim review or a data-subject access request.

## When a change takes effect

The portal reads the roles from the person's sign-in. A new assignment reaches them when they next sign in: at once if they select **Sign out** (top right of the portal) and sign back in, and otherwise within about an hour, when their sign-in expires.

Removals work the same way: a portal session that is already open keeps the role for up to about an hour.

To withdraw a permission, **remove the assignment**. Disabling the app role is not enough: Entra ID keeps issuing a disabled role to everyone who is still assigned it. See [Add app roles and get them from a token](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps).

## Check what someone holds

- **In Entra ID, for one person:** go to **Entra ID** → **Users**, open the person and select **Applications**. Every assignment is a row with its **Role**, and the **Assignment** column says whether it was made directly; assignments inherited from a group are listed too. Type the runtime app's name in the filter box to see only its rows. Someone who holds both permissions has two rows, as here, where the runtime app is named *Analytics*:

  ![A user's Applications page in the Microsoft Entra admin center, filtered to the runtime app: one row with the role Portal See PII and one with Portal Administration, both directly assigned](media/screenshots/entra-user-applications-portal-roles.png)

- **In Entra ID, for the whole app:** the enterprise application's **Users and groups** list has a row per assignment, so someone with both permissions appears twice. The role is in the **Role assigned** column, which is often off the right-hand edge of the list: the columns are a fixed width, so on many screens only *Display name* and *Object type* fit. Hold **Shift** and turn the mouse wheel over the list (or swipe sideways on a touchpad) to scroll it, or zoom the browser out until the column appears. It is normally already ticked under **Manage view** → **Edit columns**, so ticking it there doesn't help.
- **Give that list a few minutes.** A new assignment can take a few minutes to show in **Users and groups**. Straight after a second role was added, the list showed only the new one for a minute or two. Refresh before deciding a role was replaced.
- **To withdraw one permission,** find the person's row for that role in **Users and groups**, tick it and select **Remove assignment**. Their other roles are separate rows and are not affected.
- **In the portal:** only holders of `Portal.Administration` see **Administration** in the area switcher. A page the person can't use shows *"You do not have access to this page"*, with the permission, the app role to assign, and the **Application ID** the portal signs in with. If that ID isn't the app you assigned roles on, the roles are on the wrong app.
- **From a script or an export link:** a refused request gets `403`. A script receives JSON like the example below; a browser that opens an export link directly gets the `message` as plain text.

  ```json
  {
    "code": "portalPermissionRequired",
    "permission": "seePii",
    "role": "Portal.SeePII",
    "message": "This shows information about individual people, which needs the See PII permission. Ask an Entra ID administrator to assign you the Portal.SeePII app role."
  }
  ```

## Restrict who can sign in

The roles decide what people can see once they are in. They don't decide who gets in. By default **any account in your directory, guests included, can sign in** and read the aggregate insights. To limit sign-in to people you name:

1. Open the enterprise application (see [Step 2](#step-2-assign-the-roles)) and select **Properties**.
2. Set **Assignment required?** to **Yes** (older versions of the portal call it *User assignment required?*), then select **Save**.

From then on only people assigned to the application, directly or through a group, can sign in. Anyone else is stopped at sign-in with `AADSTS50105` (*"…to block users unless they are specifically granted ('assigned') access to the application"*).

- **Everyone now needs an assignment, including people who should only see aggregates.** Both portal roles grant more than that, so create a third app role for them — for example with the **Value** `Portal.Reader`, the display name `Portal reader (aggregate insights only)` and **Users/Groups** — and assign that. The portal ignores roles it doesn't recognise, so this role only lets the person sign in.
- **Assignments made before the roles existed** show the role **Default Access**. They grant neither permission.
- **Global Administrators can always sign in**, whatever this setting says. Without a role they too see only the aggregates.
- Leave **Enabled for users to sign-in?** at **Yes**. Setting it to **No** switches off the whole application, including for the import web-jobs, which authenticate as the same app.

See [Restrict a Microsoft Entra app to a set of users](https://learn.microsoft.com/en-us/entra/identity-platform/howto-restrict-your-app-to-a-set-of-users).

## Switching enforcement off temporarily

If you can't assign the roles in time for an upgrade, set the web app's `EnforcePortalRoles` app setting to `false` (**App Service** → **Environment variables** → **App settings**). Saving app settings restarts the web app.

- `false` restores the behaviour from before build 1846: **everyone who can sign in holds both permissions**, including access to data about individual people. While it's off, the Administration area shows a warning.
- While it's off, an administrator's [report filter](Report%20Filter) is not a security boundary: anyone can change it, or switch it off for their own view.
- Only `false`, in any letter case, switches enforcement off. A missing or empty setting, or any other value (`0`, `no`, a typo), leaves the roles enforced: a typo in a security switch never widens access.
- The installer doesn't write this setting, and keeps it when you re-run it. Remove it, or set it to `true`, once the roles are assigned.

## Teams deep analytics: delegated Graph permissions

Teams deep analytics is the portal's only use of Microsoft Graph *as the signed-in person*, and it is optional. Signing in to the portal asks for `openid email profile` and nothing else, so the rest of the portal works without anything in this section. (Before Stable build 1846, every sign-in asked for these permissions — see [Known issues](Known%20Issues#aadsts65001-the-user-or-administrator-has-not-consented-to-use-the-application-with-id).)

### Add the permissions

On the runtime app registration:

1. Select **API permissions** → **Add a permission** → **Microsoft Graph** → **Delegated permissions**.
2. Select `Team.ReadBasic.All` and `ChannelMessage.Read.All`, then **Add permissions**.
3. Select **Grant admin consent for** *your organisation*. `ChannelMessage.Read.All` always needs an administrator's consent, and when **Assignment required?** is **Yes**, users can't consent to anything themselves.

Choose **Delegated permissions**, not **Application permissions**. Both names exist as both types, and the application versions don't help here.

### Connect and authorise Teams

1. Someone holding `Portal.Administration` opens **Administration** → **Teams permissions**.
2. If the page has no Graph access for them yet, it offers **Connect to Microsoft Teams**. The portal asks Entra ID for `openid email profile offline_access Team.ReadBasic.All ChannelMessage.Read.All`, Entra ID sends them straight back, and the page lists the Teams they belong to.
3. Authorising a Team stores that person's delegated refresh token for it in the `TeamsAuth` partition of the `AnalyticsState` table, in the solution's own storage account. The importer reads that Team's channels with it on its next cycle.

The connection is held in the portal session. When the session ends, or the token stops working, the page offers **Connect to Microsoft Teams** again; Teams that are already authorised keep their own stored token. Teams deep analytics also needs the `Storage` connection string, which the installer sets. Without it the page says so, and nothing can be authorised.

> **Upgrading from a build before 1846?** Team authorisations used to be kept in Redis, which is no longer used, and they were not carried over. Authorise each Team again after upgrading.

### If Entra ID refuses

The admin comes back to the page, still signed in, with *"Microsoft Teams isn't connected"* and the Entra ID error code:

| What happened | Typical codes | What to do |
|---|---|---|
| The permissions aren't granted to the runtime app | `AADSTS65001`, `AADSTS65005`, `AADSTS90094`, `AADSTS650056`, `AADSTS650057` | [Add the permissions](#add-the-permissions) and grant admin consent, then connect again |
| The request was cancelled or declined | `AADSTS65004` | Connect again and accept. If Entra ID asked for an administrator's approval, grant admin consent first |
| Anything else | Any other | Look in the web app's Application Insights under the operation name *Web Teams connection* |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No **Administration** in the area switcher | The sign-in carries no `Portal.Administration` | Assign it ([Step 2](#step-2-assign-the-roles)), then sign out and back in |
| *"You do not have access to this page"* | The permission it names is missing | Assign the app role it names, on the app whose Application ID it shows |
| *"Individual details are hidden"* | No `Portal.SeePII` | Assign it, if that person should see individual people |
| A role is assigned but nothing changed | The session started before the assignment; the person is only in a *nested* group; the role's **Value** is misspelt; or the role is on another app registration | Sign out and back in; assign a group they belong to directly; correct the Value; compare the Application ID on the access-denied message |
| Someone who should hold both permissions has only one | The second role was given with **Edit assignment**, which replaces the role instead of adding one | Add the missing role with **Add user/group** ([Step 2](#step-2-assign-the-roles)), then check the person's **Applications** page ([Check what someone holds](#check-what-someone-holds)) |
| **Users and groups** doesn't show which role someone has | The **Role assigned** column is off the right-hand edge of the list | Scroll the list sideways (**Shift** + mouse wheel) or zoom out, or use the person's **Applications** page — see [Check what someone holds](#check-what-someone-holds) |
| `AADSTS50105` at sign-in | **Assignment required?** is **Yes** and the person has no assignment | Assign them a role — the [reader role](#restrict-who-can-sign-in) if they should only see aggregates |
| *"Portal permissions could not be checked, so administration features and individual details are hidden."* | The portal couldn't read `/api/PortalAccess` | Reload. If it persists, check the web app's Application Insights |
| *"Role checks are switched off for this deployment (EnforcePortalRoles=false)…"* | `EnforcePortalRoles` is `false` | Remove the setting once the roles are assigned |
| *"Microsoft Teams isn't connected"* | The delegated Teams permissions are missing or not consented | See [If Entra ID refuses](#if-entra-id-refuses) |
| A report is refused with a message about *"the filter a portal administrator set"*, or with the See PII message while a report filter applies | The administrator's report filter can't be applied, or it leaves a reader without See PII fewer than five people | See [Report filter → When reports are refused or empty](Report%20Filter#when-reports-are-refused-or-empty) |
| `AADSTS50011` at sign-in | The reply URL doesn't match | See [Runtime app reply URLs](Runtime%20App%20Reply%20URLs) |

## What this does and does not protect

- **It controls what the portal shows, not what the database holds.** Anyone with direct access to the SQL database can read everything, including every table these permissions hide in the portal. Give database access only to people who may see data about individuals: see [Security model → Give yourself access to query the database](Security%20Model#give-yourself-access-to-query-the-database).
- **Aggregates are shown to everyone who can sign in.** Copilot Adoption leaves out segments smaller than its minimum size (`MinSeatsPerSegment`, 5 seats), but other reports can show a small count, and a small enough group can point to a person.
- **Page addresses are not treated as personal.** Web activity lists the pages people visited, and every portal user sees those addresses. An address can contain a person's name, as a OneDrive address does.
- **Azure resource names and tags are not treated as personal.** Agent costs can break Azure spend down by resource, resource group, subscription, or the tag you chose to import (`TagKey:` in `AzureCostGroupBy`). If a name or tag value identifies a person, for example an `Owner` tag holding an email address, every portal user sees it. Import a tag such as a cost centre instead if that matters to you.
- **The Administration area shows operational records, not reports about people, but they can still name accounts.** The install log records who ran the installer and the installer configuration, which includes the SQL administrator and database user accounts. Service health can show an error message that names a user. Assign Administration to people you trust with that.

## Related pages

- [App registrations setup](App%20Registrations%20Setup)
- [Runtime app reply URLs](Runtime%20App%20Reply%20URLs)
- [The web portal](Web%20Portal)
- [Report filter](Report%20Filter)
- [Security & permissions model](Security%20Model)
