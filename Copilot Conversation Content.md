Copilot conversation capture and response summaries are separate opt-ins for the [interaction history import](Copilot%20Reports%20and%20Prompt%20History#copilot-ai-interaction-history-prompt-history). Both are off by default. Turning capture off does not delete the text already retained.

## Runtime SQL access

The importer and portal use the `conversation_content_service` database role. A full Entra-authenticated deployment adds the App Service's managed identity to this role; a schema-only upgrade creates the role but does not add that identity. The importer needs it even with both capture switches off, so it can expire content captured earlier. If you use a least-privileged custom SQL login instead of the installer's database-owner login, add its database user to the role.

A DBA can re-run the installer deployment or grant and verify the existing user in the analytics database. Replace the synthetic name with the correct database user:

```sql
ALTER ROLE conversation_content_service ADD MEMBER [ContosoAnalytics];
SELECT IS_ROLEMEMBER(N'conversation_content_service', N'ContosoAnalytics'); -- 1 means member
```

### Log lines to look for

| Importer message (excerpt) | What to check |
|---|---|
| `the capture policy could not be recorded and expired content was not deleted this cycle (service-role-missing)` | Information when both capture switches are off; Warning when either is on. Check the runtime user and its role membership even if you are not taking new captures. |
| `nothing is captured this cycle because the content store could not be read (no-content-role)` | The history import reached capture but cannot read the store. Check the analytics database and runtime user and grant `conversation_content_service` if missing. A reader or auditor role is not a substitute. |

After correcting the role, look for the normal conversation-content maintenance status on the next importer cycle. If capture is on, verify that the next due history import can start it; for summaries, the model configuration must also be valid.

## Read permissions and auditing

Grant the [portal Conversation Content role](Portal%20Permissions#copilot-conversations) only to approved readers. SQL access is separate: `db_datareader` alone cannot read the content tables. Use `conversation_content_reader` for approved SQL reads rather than privileged database roles. These controls do not constrain `dbo` or a principal with enough privileges to grant itself access. On SQL Server or Managed Instance this includes, as applicable, `sysadmin`, `securityadmin` and principals with `CONTROL SERVER`; on Azure SQL Database review the server and database administrators and their effective permissions separately.

From [Stable 1871](https://github.com/pnp/Microsoft365-Analytics-Insights/releases/tag/1871), reads and searches no longer produce product access-audit records. Older records remain subject to their existing retention. If read auditing is required, arrange independent SQL auditing and verify that it captures the required operations before upgrading.

## Conversation list upgrade and paging

When your release includes `202612181430001_PinConversationThreadPages`, apply it after `202612181000001_BoundConversationCaptureGapStatus`. For a manual upgrade, run the matching `.manual.sql` as a database owner, outside a transaction. Pause portal conversation reads and the Office 365 importer WebJob during the upgrade, deploy the matching portal, then resume and restart any open listings. The migration adds nullable metadata without rewriting existing messages or rebuilding indexes. It changes no permissions or capture settings.

On the upgraded database, a list continuation uses the last committed capture version from page one. A newly captured body or summary no longer moves a conversation out of the unread portion of the list; start a new list to see new captures. Retention and deletion still apply immediately to subsequent pages.

If you call `conversation_content.list_threads` directly, carry the `capture_version` from the fourth result set as `@capture_version` alongside the returned resume time and interaction ID. Keep the original date range and filters. Keyword search can still return a conversation on more than one SQL page when older messages also match; the portal deduplicates verified matches. Large HTML and attachment-envelope display previews are omitted rather than cut mid-markup. Those messages remain readable when you open the conversation, and keyword verification still uses the full candidate.

## What a keyword search finds

The portal and a direct SQL call don't search in quite the same way.

- **In the portal**, a search checks the words as a reader sees them. It finds text even when the stored message splits it with formatting or writes a character as a code. A search that finds nothing still isn't proof that the words were never used, and the page says so.
- **If you call `conversation_content.list_threads` yourself**, SQL searches the text **as it is stored**. It can miss words that formatting splits, such as `quarterly <b>forecast</b>`, and characters stored as codes, such as an apostrophe written as `&#39;`. So it misses more than the portal does.

This is a deliberate limit. Searching the displayed text in SQL would mean keeping a second copy of every conversation. To find as much as possible, search in the portal.
