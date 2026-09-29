# Portal permissions

*Not yet released: in development under [#660](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/660) and [#661](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/661).*

What someone sees in the [web portal](Web%20Portal) depends on two permissions, granted as **Entra ID app roles** on the portal's app registration:

| Who | What they see |
|---|---|
| Anyone who can sign in to the portal | **Insights, aggregates only.** Every chart, count, percentage and department or country breakdown. No names. |
| **+ See PII** (`Portal.SeePII`) | Also **data about individual people**: per-person lists, named rankings, and their exports. |
| **+ Administration** (`Portal.Administration`) | Also the **Administration** area: service health, logs, profiling, Teams permissions, service configuration. |

The two permissions are **independent**. Administration does not include See PII, so an operator can run the service without seeing the reports' data about individual people. The Administration area's own logs and install history can still name some accounts; see [What this does and does not protect](#what-this-does-and-does-not-protect). **User data lookup** is both administrative and about one named person, so it needs both.

> **Enforced by default.** A deployment that has not set the roles up shows every user aggregates only, and shows nobody the Administration area. See [Upgrading from an earlier build](#upgrading-from-an-earlier-build).

---

## What each permission unlocks

### See PII

| Page | Without See PII | With See PII |
|---|---|---|
| Copilot Adoption | Every aggregate, and the **Excel workbook without its per-person sheets** | Also the licensed-user, licence-opportunity and Cowork readiness lists, their CSV exports, the per-person workbook sheets, and the accountability roll-up by manager |
| Licence activity | The overview and the totals-only Excel export | Also the **People** tab (who holds a licence, most and least active) and an export that includes them |
| Teams Explorer | Every aggregate, including power users per department | Also the champion and dormant-user lists on the **People** tab, with their CSV exports, and the top meeting organisers and attendees |
| Agent costs | Every aggregate | Also the per-user Copilot Studio credits table |
| DLP impact | Every aggregate, including *how many* people were affected | Also the table of the people DLP blocked |

Where something is withheld, the page says so in its place rather than showing an empty table that would read as "no data".

**Why the manager roll-up counts as personal.** Copilot Adoption's accountability roll-up is grouped by **direct manager**, so every row is labelled with a manager's sign-in name and describes that manager's team.

### Administration

Everything under the **Administration** tab. Without the permission the tab is not shown, and a bookmarked Administration address explains which permission is missing instead of opening the page. The Insights overview's service-health snapshot is part of the admin side too, so it is not shown to readers without the permission.

---

## Set it up

You need to be able to edit the app registration (for example **Application Administrator** or **Cloud Application Administrator**) and to assign users to its enterprise application.

### 1. Create the two app roles

On the **runtime** app registration, which is the one the web app signs in with. Its application (client) ID is the web app's `ClientID` app setting, and the installer calls it the runtime account.

In the Entra admin center: **App registrations** → *your runtime app* → **App roles** → **Create app role**, twice:

| Display name | Allowed member types | Value | Description |
|---|---|---|---|
| Portal - Administration | Users/Groups | `Portal.Administration` | See and use the Administration area of the analytics portal. |
| Portal - See PII | Users/Groups | `Portal.SeePII` | See data about individual people in the analytics portal: per-person lists, named rankings and their exports. |

Tick **Do you want to enable this app role?** on both. The **Value** is what the portal checks, so type it exactly as shown.

Or with the Azure CLI, in Windows PowerShell 5.1 or PowerShell 7. This adds the two roles and keeps any roles the app already has:

```powershell
$appId = '<runtime app client ID>'
# ForEach-Object unrolls the array the same way in both PowerShell editions. origin is read-only in
# Microsoft Graph, so it is left out of what is sent back.
$existing = @(az ad app show --id $appId --query appRoles -o json | Out-String | ConvertFrom-Json |
    ForEach-Object { $_ } | Select-Object -Property * -ExcludeProperty origin)
$wanted = @(
    [ordered]@{ allowedMemberTypes = @('User'); displayName = 'Portal - Administration'; value = 'Portal.Administration'
        description = 'See and use the Administration area of the analytics portal.'; id = (New-Guid).Guid; isEnabled = $true },
    [ordered]@{ allowedMemberTypes = @('User'); displayName = 'Portal - See PII'; value = 'Portal.SeePII'
        description = 'See data about individual people in the analytics portal: per-person lists, named rankings and their exports.'; id = (New-Guid).Guid; isEnabled = $true }
)
$roles = @($existing) + @($wanted | Where-Object { $_.value -notin @($existing | ForEach-Object { $_.value }) })
$file = New-TemporaryFile
[IO.File]::WriteAllText($file.FullName, (ConvertTo-Json -InputObject $roles -Depth 5))
az ad app update --id $appId --app-roles "@$($file.FullName)"
Remove-Item $file
```

> `--app-roles` **replaces** the app's whole list of roles, which is why the script reads the existing ones first. Running it twice is harmless: the second run finds both roles and sends the list back unchanged.

### 2. Assign people to the roles

**Enterprise applications** → *your runtime app* → **Users and groups** → **Add user/group** → choose the users or groups → **Select a role** → **Assign**. Assign a person to both roles if they need both.

- Assigning a **group** needs Microsoft Entra ID P1 or P2. Only **direct** members of the group get the role, because nested groups are not supported for app role assignment.
- While you are there, consider setting **Properties → Assignment required?** to **Yes**, so that only people you have assigned can sign in to the portal at all. An app registration created in the admin center defaults to **No**, which lets every user in the tenant sign in and read the aggregates.

### 3. Sign out and back in

The roles are read when you sign in, and a portal sign-in lasts as long as the Entra ID token behind it: one hour, unless your tenant has a token lifetime policy. The portal then renews the sign-in by itself, so a change reaches everyone within about an hour. To see it straight away, use **Sign out** in the portal header, then open the portal again.

Removing a role works the same way. Someone who is signed in keeps the permission until their sign-in renews, within about an hour.

### 4. Check

With **Administration**, the **Administration** tab appears. With **See PII**, Copilot Adoption shows its per-person lists. Without a permission, the page names the app role to ask for.

---

## Turning role checks off

Not recommended. **App Service** → **Configuration** → **Application settings** → add `EnforcePortalRoles` with the value `false`, then save, which restarts the app. Every signed-in user then holds both permissions, which is how the portal behaved before this feature. The Administration area shows a warning for as long as it is off.

- Only the exact value `false` (in any case) turns checks off. Anything else, including an empty value or a typo, keeps them on: a mistake in a security switch must never widen access.
- The installer does not write this setting and keeps it across upgrades, like any other application setting you add by hand.

---

## Upgrading from an earlier build

Before this release everyone who could sign in to the portal saw everything. After it, a deployment where the roles have not been set up shows every user **aggregates only** and shows **nobody** the Administration area.

To keep people working through the upgrade:

1. **Before upgrading**, create the two app roles and assign them ([Set it up](#set-it-up) steps 1 and 2). An older build ignores roles, so this is safe to do in advance.
2. Upgrade.
3. Ask users to sign out and back in.

If you cannot set the roles up in time, set `EnforcePortalRoles=false` before upgrading and remove it once the roles are assigned.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *This needs the Administration permission. Ask an Entra ID administrator to assign you the Portal.Administration app role.* | Your sign-in carries no `Portal.Administration` role. | Assign the role, then sign out and back in. |
| *This shows information about individual people, which needs the See PII permission. Ask an Entra ID administrator to assign you the Portal.SeePII app role.* | Your sign-in carries no `Portal.SeePII` role. | As above, with `Portal.SeePII`. |
| Assigned through a group, but still refused | The person is in a group nested inside the assigned one, or the tenant has no Entra ID P1. | Assign the group they are directly in, or assign the person directly. |
| An assignment changed, but the portal did not | The roles are read at sign-in, and a sign-in lasts about an hour. | Sign out and back in, or wait up to an hour. |
| An export link opens a plain page saying *This shows information about individual people, which needs the See PII permission…* (always in English) | A per-person export was opened from a saved or shared link by someone without See PII. | Expected. The portal hides those export buttons from people without the permission. |
| Everyone can suddenly see names and the Administration area | `EnforcePortalRoles` is set to `false`. | Remove the setting, or set it to `true`. |

---

## What this does and does not protect

- **It controls what the portal shows, not what the database holds.** Anyone with direct access to the SQL database can read everything, including every table these permissions hide in the portal. Give database access only to people who may see personal data: see [Security model → Give yourself access to query the database](Security%20Model#give-yourself-access-to-query-the-database).
- **Aggregates are shown to everyone who can sign in.** Copilot Adoption leaves out segments smaller than its minimum size (`MinSeatsPerSegment`, 5 seats), but other reports can show a small count, and a small enough group can point to a person.
- **Page addresses are not treated as personal.** Web activity lists the pages people visited. A OneDrive address can contain its owner's name, and those addresses are shown to every portal user.
- **Azure resource names and tags are not treated as personal.** Agent costs can break Azure spend down by resource, resource group, subscription, or the tag you chose to import (`TagKey:` in `AzureCostGroupBy`). If a name or tag value identifies a person, for example an `Owner` tag holding an email address, every portal user sees it. Import a tag such as a cost centre instead if that matters to you.
- **The Administration area shows operational records, not reports about people, but they can still name accounts.** The install log records who ran the installer and the installer configuration, which includes the SQL administrator and database user accounts. Service health can show an error message that names a user. Assign Administration to people you trust with that.
