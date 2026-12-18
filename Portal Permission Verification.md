[Portal Permissions](Portal%20Permissions) → **Portal Permission Verification**

**Setting this up for the first time?** Follow the [illustrated guide to creating and assigning portal roles](Portal%20Permissions). If access is already configured, start with the symptom:

| What happened? | Start here |
|---|---|
| Sign-in works, but a page, a name or a role is missing | [Check the current sign-in](#check-what-someone-holds) · [Troubleshooting](#troubleshooting) |
| Entra blocks sign-in, or too many people can get in | [Restrict who can sign in](#restrict-who-can-sign-in) |
| Someone can see more than you assigned | [Check role enforcement](#switching-enforcement-off-temporarily) · [What portal roles protect](#what-this-does-and-does-not-protect) |
| The Teams connection asks for consent | [Teams deep analytics](#teams-deep-analytics-delegated-graph-permissions) |

## Check what someone holds

1. **Check the app.** On *You do not have access to this page*, note the role and **Application ID**. Match that ID to the [runtime registration](Portal%20Permissions#find-the-runtime-app), not the installer registration.
2. **Check the person.** In **Entra ID → Users**, open the person and select **Applications**. Find the runtime enterprise application. Check each role and its source: a direct assignment or direct membership of an assigned group. Nested groups don't count.
3. **Check the assignments.** In the enterprise application's **Users and groups**, look for [one row per assignment](Portal%20Permissions#step-3-check-access). **Role assigned** is often already ticked under **Manage view → Edit columns**, but off screen. Scroll sideways or zoom out. Allow a few minutes, then **Refresh** before deciding a role was replaced.
4. **Check a fresh sign-in.** Ask the affected person to **Sign out** of the portal, sign back in and [check the expected pages](Portal%20Permissions#step-3-check-access). Your own sign-in only shows your permissions.

### Check the effective permissions without opening personal data

In the **same signed-in browser**, open `/api/PortalAccess` on the portal's own site, for example `https://contoso-analytics.azurewebsites.net/api/PortalAccess`. This read-only check doesn't retrieve reports or messages.

| Field | What to check |
|---|---|
| `applicationId` | Matches the runtime **Application (client) ID**. |
| `enforced` | Normally `true`. If `false`, [check the deployment setting](#switching-enforcement-off-temporarily) before trusting an assignment test. |
| `permissions` | The **effective** flags `administration`, `seePii` and, since Stable 1867, `conversationContent`. For the [two-role example](Portal%20Permissions#step-3-check-access) expect `true`, `true`, `false` respectively. |
| `roles` | The role **values the portal recognises**, not a list of grants. Seeing `Portal.ConversationContent` here doesn't mean the person can read conversations. |

On **Stable 1867** with `enforced: false`, `seePii: true` applies to reports but doesn't prove the person can see names in conversations. Check for `Portal.SeePII` in Entra. [Compare builds](#switching-enforcement-off-temporarily).

### When an API refuses access

A missing permission on a protected operation returns `403`. A browser opening an export link directly gets the message as plain text. A script gets JSON, for example:

```json
{
  "code": "portalPermissionRequired",
  "permission": "seePii",
  "role": "Portal.SeePII",
  "message": "This shows information about individual people, which needs the See PII permission. Ask an Entra ID administrator to assign you the Portal.SeePII app role."
}
```

## Restrict who can sign in

**Optional.** Giving one person an app role doesn't stop others signing in. By default, anyone in your directory who passes your sign-in policies, including guests, can read aggregate insights.

**Before restricting sign-in**, assign everyone who should still be able to use the portal. An existing portal role assignment counts. For an aggregate-only reader, don't give them a privileged role just to get them in:

- [Create an additional role](Portal%20Permissions#fill-in-one-form-per-role) with **Users/Groups**, display name `Portal reader`, value `Portal.Reader` and description *Read aggregate insights only*. Enable it and [assign it](Portal%20Permissions#step-2-assign-the-roles). This is a **custom sign-in assignment**, not a fourth portal permission. The portal ignores that value. It doesn't cancel any other permission.
- Older **Default Access** assignments also grant no portal permissions. Check for grants from groups as well. Keep role enforcement on.
- When assignment is required, people can't grant user consent to the app themselves. Have an administrator review the app's required consents first.

1. On the [runtime enterprise application](Portal%20Permissions#open-the-matching-enterprise-application), select **Manage → Properties**. Leave **Enabled for users to sign-in?** at **Yes**. Disabling this app can also stop the import jobs that use it.
2. Change **Assignment required?** from **No** (shown below) to **Yes**, then select **Save**. Older versions call this *User assignment required?*

![Enterprise application Properties before restriction. Keep Enabled for users to sign-in at Yes; change Assignment required, shown at No, to Yes to restrict sign-in.](media/screenshots/portal-roles-sign-in.png)

**Verify with a non-admin account.** An assigned reader should get in. An unassigned user is stopped at sign-in with `AADSTS50105`. Entra **Global Administrators** are exempt from this sign-in requirement, but don't automatically get portal permissions. See [Restrict a Microsoft Entra app to a set of users](https://learn.microsoft.com/en-us/entra/identity-platform/howto-restrict-your-app-to-a-set-of-users).

## Switching enforcement off temporarily

**Keep `EnforcePortalRoles` absent or `true`.** Don't switch it off to fix one person's access. With `false`, **every signed-in user** gets Administration and See PII. Anyone can change or bypass the [report filter](Report%20Filter). An aggregate-only assignment no longer protects you.

**Check this before upgrading a deployment that retains conversations.** The installer preserves the setting.

| Portal build | With `EnforcePortalRoles=false` |
|---|---|
| Stable 1846–1866 | Everyone who signs in has Administration and See PII. The conversations page doesn't exist. |
| [Stable 1867](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1867) | Reading retained conversations still requires the actual `Portal.ConversationContent` assignment. Sign-in names and searching by person on that page still require the actual `Portal.SeePII` assignment. |
| Builds containing the [post-1867 change in PR #1003](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/1003) | **Every signed-in user gets all three permissions**, including retained conversation text and names. This does not enable capture. |

The setting is under **App Service → Environment variables → App settings**. Only `false` (case-insensitive) turns checks off. Missing, empty or mistyped values, including `0` and `no`, leave them on. The portal warns when checks are off. Saving app settings restarts the web app.

If an earlier upgrade left it off, [assign the intended roles](Portal%20Permissions#step-2-assign-the-roles), remove the setting or set it to `true`, then check a fresh sign-in for an operator and an aggregate-only reader.

## Teams deep analytics: delegated Graph permissions

Teams deep analytics is one of two optional features that use Microsoft Graph *as a signed-in person*. The other is [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection), which has its own, separate connection: someone holding `Portal.Administration` connects a reader account with an active **Global Reader** role, using four delegated `CopilotCostManagement…Read.All` Microsoft Graph permissions (with admin consent) plus `offline_access`. Its delegated token reads every person's credit balance, so decide deliberately who may connect it; see [its connection permissions and setup](Experimental%20Copilot%20Credit%20Connection#connection-permissions-and-setup). Signing in to the portal asks for `openid email profile` and nothing else, so the rest of the portal works without anything in this section. (Before Stable build 1846, every sign-in asked for the Teams permissions — see [Known issues](Known%20Issues#aadsts65001-the-user-or-administrator-has-not-consented-to-use-the-application-with-id).)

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

**Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)):

- If the web app can't reach Microsoft Entra ID to refresh your connection (Entra ID unreachable, a timeout, throttling or a server error), the page says *Couldn't reach Microsoft Entra ID to refresh your Teams connection. Try again in a few minutes.* and offers **Try again** instead of **Connect to Microsoft Teams**. Connecting again wouldn't help: it ends by asking the same Entra ID endpoint, from the same server. **Connect to Microsoft Teams** is still offered when your connection has expired, been revoked, or needs you to sign in again (for example for MFA or a Conditional Access policy).
- The importer keeps each Team's stored token unless Entra ID or Microsoft Graph shows the token itself is no good: a Conditional Access block, an outage, throttling, or the importer's own expired client secret no longer delete it. It also stores each renewed refresh token, so an authorisation no longer lapses about 90 days after it was given. See [Teams and calls troubleshooting → when a Team's authorisation is kept or removed](Teams%20and%20Calls%20Troubleshooting#teams-deep-analytics-when-a-teams-authorisation-is-kept-or-removed).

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
| No **Administration** in the area switcher | The sign-in carries no `Portal.Administration` | Assign it ([Step 2](Portal%20Permissions#step-2-assign-the-roles)), then sign out and back in |
| *"You do not have access to this page"* | The permission it names is missing | Assign the app role it names, on the app whose Application ID it shows |
| *"Individual details are hidden"* | No `Portal.SeePII` | Assign it, if that person should see individual people |
| A role is assigned but nothing changed | The session started before the assignment; the person is only in a *nested* group; the role's **Value** is misspelt; or the role is on another app registration | Sign out and back in; assign a group they belong to directly; correct the Value; compare the Application ID on the access-denied message |
| Only **Default Access** is offered | The app has no enabled user roles yet, or this is the wrong enterprise application | Match the client ID, check **Users/Groups** and **Enabled** in [Step 1](Portal%20Permissions#step-1-create-the-app-roles), then reopen **Add user/group** |
| A previous role disappeared | **Edit assignment** replaces a role instead of adding one | Use **Add user/group** again for the missing role ([Step 2](Portal%20Permissions#step-2-assign-the-roles)), then [check all assignment sources](#check-what-someone-holds) |
| **Copilot conversations** is missing | Older portal build or no `Portal.ConversationContent` | Check the portal is Stable 1867 or later and [check the current sign-in](#check-what-someone-holds). Neither Administration nor See PII grants content access. |
| Conversations open, but people have labels and there's no person filter | No `Portal.SeePII` for conversations | This is expected with Conversation Content alone. Only [add See PII](Portal%20Permissions#step-2-assign-the-roles) if approved. |
| Conversations open, but there's no content for the period | Capture is separate from access. A period can predate capture, be outside retention or not have been imported yet. | Check **What this deployment keeps** and the coverage notes. An empty result isn't proof of no activity. [How conversation access works](Portal%20Permissions#copilot-conversations) |
| The portal reports `conversation_content_service` is missing | The portal's database identity lacks its SQL service role | Ask the DBA to check the deployment's database permissions. Giving the human reader more Entra app roles won't fix it. |
| **Users and groups** doesn't show which role someone has | The **Role assigned** column is off the right-hand edge of the list | Scroll the list sideways (**Shift** + mouse wheel) or zoom out, or use the person's **Applications** page — see [Check what someone holds](#check-what-someone-holds) |
| `AADSTS50105` at sign-in | **Assignment required?** is **Yes** and the person has no assignment | Assign them a role — the [reader role](#restrict-who-can-sign-in) if they should only see aggregates |
| *"Portal permissions could not be checked, so administration features and individual details are hidden."* | The portal couldn't read `/api/PortalAccess` | Reload. If it persists, check the web app's Application Insights |
| *"Role checks are switched off for this deployment (EnforcePortalRoles=false)…"* | `EnforcePortalRoles` is `false` | Remove the setting once the roles are assigned |
| *"Microsoft Teams isn't connected"* | The delegated Teams permissions are missing or not consented | See [If Entra ID refuses](#if-entra-id-refuses) |
| *"Couldn't reach Microsoft Entra ID to refresh your Teams connection. Try again in a few minutes."* (since Stable 1856) | The web app couldn't reach Microsoft Entra ID, or Entra ID timed out, throttled or failed | Wait, then select **Try again**. If it persists, check the web app's outbound access to Microsoft Entra ID |
| A report is refused with a message about *"the filter a portal administrator set"*, or with the See PII message while a report filter applies | The administrator's report filter can't be applied, or it leaves a reader without See PII fewer than five people | See [Report filter → When reports are refused or empty](Report%20Filter#when-reports-are-refused-or-empty) |
| `AADSTS50011` at sign-in | The reply URL doesn't match | See [Runtime app reply URLs](Runtime%20App%20Reply%20URLs) |

## What this does and does not protect

- **Portal roles don't govern direct SQL or separately published Power BI reports.** Review [database access](SQL%20Entra%20Access#give-yourself-access-to-query-the-database) separately. `db_datareader` alone doesn't grant access to conversation content. `conversation_content_reader` uses the governed procedure; `conversation_content_auditor` reads historical audit rows, not the messages. From Stable 1871, reads write no new product audit records. Review [privileged SQL roles and independent auditing](Copilot%20Conversation%20Content#read-permissions-and-auditing).
- **Conversation text can identify people.** Hiding account names doesn't redact the text. The global report filter doesn't restrict [Copilot conversation searches](Portal%20Permissions#copilot-conversations).
- **Aggregate reports are available to everyone who can sign in.** [Small-group withholding](Portal%20Permissions#small-groups-withheld-from-readers-without-see-pii) reduces the risk of identifying a person but doesn't make every figure anonymous.
- **Page addresses are not treated as personal.** Web activity lists the pages people visited, and every portal user sees those addresses. An address can contain a person's name, as a OneDrive address does.
- **Azure resource names and tags are not treated as personal.** Agent costs can break Azure spend down by resource, resource group, subscription, or the tag you chose to import (`TagKey:` in `AzureCostGroupBy`). If a name or tag value identifies a person, for example an `Owner` tag holding an email address, every portal user sees it. Import a tag such as a cost centre instead if that matters to you.
- **The Administration area shows operational records, not reports about people, but they can still name accounts.** The install log records who ran the installer and the installer configuration, which includes the SQL administrator and database user accounts. Service health can show an error message that names a user. Assign Administration to people you trust with that.

## Related pages

- [App registrations setup](App%20Registrations%20Setup)
- [Runtime app reply URLs](Runtime%20App%20Reply%20URLs)
- [The web portal](Web%20Portal)
- [Report filter](Report%20Filter)
- [Security & permissions model](Security%20Model)

---

[Return to Portal Permissions](Portal%20Permissions) · [All topics in this guide](Portal%20Permissions#guide-topics)
