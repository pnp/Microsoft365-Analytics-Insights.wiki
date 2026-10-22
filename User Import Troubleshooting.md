[Troubleshooting](Troubleshooting) → **User Import Troubleshooting**

### New users and user changes stop arriving (expired user delta token)

**Affects:** builds without the fix for [#664](https://github.com/pnp/Microsoft365-Analytics-Insights/issues/664), which is every stable build up to and including 1843, when the user import's checkpoint was kept in **Azure Cache for Redis**. Without Redis, those builds held the token in memory, so every user import read the full user list and the token could never get old. The fix shipped in Stable build 1846, which keeps the checkpoint in the solution's `AnalyticsState` Azure table instead.

**Symptoms**

* New Entra users are not imported. A user can still appear as a basic row created from their activity, but with no department, job title, office, manager or Entra object ID.
* Changes to existing users stop arriving: department, job title, office, manager, company, country, state, postal code, usage location and mail. Every breakdown by department or organisation freezes on the day the token stopped working.
* Nothing looks wrong: every run still records a `FinishedSectionImport` event for **User metadata refresh**.

**Log signature.** Every user import writes this error (the token, date and IDs vary):

```text
Got HTTP exception calling https://graph.microsoft.com:443/v1.0/users/delta?$select=...&$expand=manager&$deltatoken=<token>: ... 400 ... Response body: {"error":{"code":"Request_UnsupportedQuery","message":"DeltaLink older than 30 days is not supported.", ...}}
```

followed by `User import - read 0 updated users from Graph API, using last delta.` That second line on its own is normal: it also appears when nothing changed in the tenant between two runs. What identifies this problem is **the same `/users/delta` error on every run**. To check, run this query against the deployment's Application Insights:

```kusto
traces
| where timestamp > ago(30d)
| where severityLevel == 3
| where message contains "/users/delta" and message contains "Request_UnsupportedQuery"
| summarize runs = count(), first_seen = min(timestamp), last_seen = max(timestamp)
```

On a build with the fix, expect at most one hit each time a token expires, immediately followed by the recovery warning shown below. A hit on every run means the build does not have the fix.

**Cause.** The user import keeps a Microsoft Graph delta token, so each run reads only what changed since the last one. Graph stops accepting a token once it is too old. In practice `/users/delta` answers `400` with error code `Request_UnsupportedQuery`; the documented forms are `410 Gone` and the error code `syncStateNotFound`. A token only gets that old when the user import has not completed for weeks: the import was switched off (`GraphUsersMetadata`), the web-job was stopped, or runs kept failing. Builds without the fix never discarded a refused token, and the stored token had no expiry, so the stall carried on indefinitely — even after whatever stopped the imports had been fixed.

**Fix: upgrade.** Builds with the fix recover without any admin action, in the same run: they discard the refused token and read the full user list again, which also catches up on everything that was missed. Expect this sequence:

```text
User import - Microsoft Graph rejected the stored /users/delta token (HTTP 400 (BadRequest), Graph error code 'Request_UnsupportedQuery'): it has expired, or Graph has reset synchronisation. Discarding the token and reading the full user list again in this run, which also catches up on every change made while it was unusable.
Cleared persisted user delta token.
User import - read 12,345 users (all) from Graph API
```

That run reads every user, like a first install, so on a large tenant it takes longer than a normal run.

On builds with the fix you can also force a full read yourself, with **Administration → User import → Clear checkpoint**. The page also shows whether a checkpoint is stored and when the user import last completed. See [Web portal → User import](Portal%20Administration#user-import).

Any other failure — `401`, `403`, `429`, `5xx` or a timeout — keeps the token, because it says nothing about the token's age. Instead the run is reported as not finished: it logs `User import - the /users/delta read stopped on page ...`, then `User import - NOT moving the user checkpoint forward: ...` and `User metadata refresh did not complete successfully; it will be retried on the next cycle.`, records no `FinishedSectionImport` event, and is tried again on the next cycle.

**On a build without the fix, upgrade.** Until you can, delete the stored token: the next run then reads the full user list, exactly as a first install does, and catches up. Those builds kept it in Azure Cache for Redis, database 0, under the key `UserDeltaCode-<tenant-id>-v2` (`UserDeltaCode-<tenant-id>` on Stable 1830 and earlier), where `<tenant-id>` is the Entra tenant GUID in lower case with hyphens. The first user import after upgrading from such a build reads every user once anyway, because the checkpoint moves to Azure Table storage and its old value isn't carried over.

### A person shows as unlicensed (or licensed) when they shouldn't

**Symptoms.** Copilot Adoption or Licence Activity lists someone as unlicensed who holds the licence in the Microsoft 365 admin center, or the other way round.

Several causes look alike, and one “last updated” date cannot distinguish them. In **1854**, open **Administration → User data lookup** (or **Troubleshoot this person** from a report row) and work through [User Licence Diagnostics](User%20Licence%20Diagnostics). Both Administration and See PII are required. Compare Graph read-only before requesting the bounded one-person refresh; do not clear the whole tenant checkpoint as the default remedy.

1. **Compare with Microsoft Graph.** This reads the person's licences from the directory now.
   * *Only in directory*: the database is behind. Check **How fresh are the stored licences?** If the user import is off or overdue, fix that first (see the Health page). Otherwise use **Refresh this person from the directory** and watch it finish.
   * *Only in database*: the licence was removed in Entra after the last licence refresh. A refresh corrects it.
   * *Match*: the stored data is right, so the cause is how the report reads it. Go to step 2.
   * *Cannot tell*: the directory's answer was incomplete (for example a missing permission), or several SKUs share one product name. Nothing will be removed on an incomplete answer.
2. **Why does a report count this person this way?** This re-runs the report's own rule for this one person.
   * A *rolling* period uses the licences stored now: someone whose licence was removed yesterday counts as unlicensed for the whole period.
   * A *past* period uses licence history, which only knows when a refresh *observed* a change, and nothing from before history tracking began.
   * A *what-if seat selection* on the report changes which licences count.
3. **Copilot seat rules and catalogue.** If the person's Copilot comes through a SKU the rules don't count, it's listed as *Rules and catalogue disagree*. The rules are not changed from the portal. Test the effect with a what-if seat selection on Copilot Adoption, and report the SKU so a later build can classify it.
4. **Import scope.** Someone outside the [user scope](User%20Scope%20and%20Purge#user-scope) is not stored, so no report can count them. While the scope can't be resolved, live reads and refreshes are unavailable rather than guessed.

**After a refresh**, the reports show the corrected licence without waiting for their caches. A refresh that found nothing to change still records the person as confirmed, which the next look at the page shows as *Last confirmed for this person*.

**Not a fix for the whole tenant.** If many people are wrong, the cause is the user import, not individual records: check the Health page and the [expired user delta token](#new-users-and-user-changes-stop-arriving-expired-user-delta-token) section above, and use **Administration > User import** to read every user again.

<a id="upcoming-optional-feature-symptoms"></a>
## Optional-feature symptoms

| Symptom | Check/remedy |
|---|---|
| Copilot Adoption returns `copilotAdoptionSettingsUnavailable` / 503 | Check `Storage`, Table DNS/network and runtime permissions. The ten-second storage deadline includes opening/reads/writes; unreadable settings refuse even a cached report. Do not bypass it with different/default scores |
| Score-settings save times out | Restore Table access, then **read current settings/history before retrying**; the write may have completed. Reload the current version, not the old form |
| Admin cannot switch a global filter off | Both **Administration and See PII** are now required; an old bypass cookie does not grant either |
| Entire licence workload is **Unknown** | Use [coverage diagnostics](Licence%20Activity%20Diagnostics#diagnosing-an-entire-service-shown-as-unknown), not a zero-usage interpretation |
| Billing says connection required/reconnect needed | Follow [delegated connection setup](Agent%20Costs%20Power%20Platform%20Access#consumption-connect-the-billing-administrator), exact callback/consent/account/Table checks |
| Billing user rows were read but the user phase failed | Check its SQL write error. Rows read are not successful persistence; a completed empty phase can legitimately succeed. A later agent/resource failure does not reverse a completed user phase |
| Prompt-category report is empty | Verify history import, durable opt-in/backend, immutable selected version, caps/failures and **ten distinct people per group**. Audit is not the text source; old discarded prompts are not automatically recategorised |
| Copilot Reports tab is missing in a history-only deployment | Deploy the matching updated portal/API and verify the interaction-history import is enabled. Audit need not be enabled; this navigation fix does not grant categorisation consent |
| Leadership is pending/stale/suppressed | Keep the importer running, check cached status, current direct membership and the small cohort/complement floor; See PII does not waive suppression |
| Catalog reports failed / usage not reported | Check Agent 365 licence, `CopilotPackages.Read.All` consent/global cloud and last completed snapshot; missing metrics are not zero/billing |

For deployment failures, distinguish SCM transport/authentication from the standalone script's required **ARM read/stop/start** rights and explicit resource-group/subscription target. A profile can upload but cannot by itself perform those management operations; rerun partial extraction with the same build after resolving the cause.

---

[Return to Troubleshooting](Troubleshooting) · [All topics in this guide](Troubleshooting#guide-topics)

[Previous: Message Tracing](Message%20Tracing) · [Next: SQL Upgrade Troubleshooting](SQL%20Upgrade%20Troubleshooting)
