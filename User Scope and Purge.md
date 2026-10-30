[Web Portal](Web%20Portal) → **User Scope and Purge**

#### User scope
How `UserGroupsFilter` resolved, and a purge of what was imported about people outside it. The filter itself, and what it does to each import, is described in [Configuration reference → Restricting imports to Entra groups](Importer%20Tuning%20Reference#restricting-imports-to-entra-groups-usergroupsfilter).

- **Filter** — the configured patterns, whether they resolved and when, and how many people are in scope. If the groups couldn't be read it says why; a `403` from Microsoft Graph means the runtime app registration is missing `Group.Read.All`. **Refresh** reads the groups again straight away; otherwise the web app re-reads them about once an hour.
- **Groups** — each matched group with its object ID, how many direct user members it has, and which patterns matched it. Patterns that matched no group are listed too.
- **People in the database** — how many users are stored, and how many of them are inside and outside the scope.

##### Purging people outside the scope
The filter only affects what is imported from now on. **Purge** removes what was imported earlier about everyone outside the scope: people imported before the filter was set, and people who have since left its groups.

| | |
|---|---|
| **Deleted** | Their audit-log events and Copilot details; web sessions, page views, clicks and searches; page comments and likes; sent-email records; Teams ownership, membership and reactions; Microsoft 365, Copilot and Cowork usage rows; Copilot interaction-history statistics; licence assignments and licence history, Copilot Studio per-user credits and Copilot reclaim exclusions; their user-organisation values; and then their user record. |
| **Anonymised** | On a Teams call with someone inside the scope, they become the anonymous **Unknown User** and their call feedback is deleted. A call with nobody inside the scope left on it is deleted. A Power App or flow they were given access to keeps its share record, without them as the recipient. People they managed are kept, with no manager, and replies to their page comments are kept, no longer linked to the comment. |
| **Kept** | Everything about people inside the scope, and tenant-wide figures such as the Copilot summaries and SharePoint site usage. The shared lists the imports look values up in - email addresses, page URLs and search terms - are not purged, so an address can remain as a recipient of email sent by someone inside the scope. Nor is the change log of user-organisation CSV imports, kept in Azure Storage, which records whom each import changed: it is a record of administrators' actions. |

**It can't be undone.** If you might need the data again, take a database backup first, or note the time you start so that Azure SQL point-in-time restore can take you back.

**When it won't start.** A purge only ever works from a list of group members read from Microsoft Graph at that moment - complete, and with at least one person in it. It won't start:
- when no filter is set, because everyone is in scope;
- when the groups can't be read completely. The last list that did resolve is never used, because someone who has joined a group since would look as if they were outside it;
- when the filter matches nobody, because that would remove everyone;
- when there is nobody outside the scope, or another purge is already running.

You also have to tick a box confirming that you understand it can't be undone.

**Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)): the number you confirm is binding. The page sends it, with the filter it showed, when you start the purge, and the purge is refused (HTTP `409`), with nothing removed, if more people are outside the scope by then, or the filter has changed. The page then shows the new numbers and asks you to tick the box again. Fewer people is fine. A running purge also never removes more people in all than the number you confirmed, even after a restart: if it finds more, it stops with *The purge stopped because more people are outside the scope than the number confirmed when it started...*.

**While it runs.** The purge works in the background, in small batches, while the imports carry on, so you can leave the page. When you come back it shows the phase, how many people it has removed, and how many rows it has changed per table: a table name counts rows deleted, and a `table.column` name counts rows kept but anonymised. Only one purge runs at a time, even when the web app has several instances, and every instance shows its progress.

- **Stop** takes effect after the current batch. What has been removed stays removed; start the purge again to finish it.
- **If the web app restarts** - a deployment, a scale operation, platform maintenance - the purge starts again by itself when the web app does, and finishes. It works out afresh who is outside the scope and removes whatever is still stored about them, so nothing is missed. This needs Azure Storage: without it, a restart stops the purge instead (see *Where it keeps its progress* below). **Since Stable 1856** ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)): if the members of the `UserGroupsFilter` groups have changed since you confirmed the purge, it stops instead, so that you can confirm again: *The purge stopped when it started again after a restart, because the members of the UserGroupsFilter groups had changed since it was confirmed...*. What it removed before stays removed.
- **Changing `UserGroupsFilter`** restarts the web app, and a running purge then stops instead of carrying on: the people it was removing were chosen under the old filter, so some may be inside the new one. Start it again to purge against the new filter. If the filter changes after you confirm a purge but before it has worked out who to remove, it removes nobody.
- **If Azure Storage can't be reached,** the page still shows the scope and the counts, but a purge can't start, because it couldn't record its progress. A purge that loses it part-way stops and says so; what it removed stays removed, and starting it again finishes the job.
- **People with new data.** The imports keep running during a purge. They re-read the groups about once an hour, so for up to an hour they can still import data about someone who has just left a group - and if they haven't been able to read the groups since they started, they import everyone. Anyone outside the scope who gets new data after the purge has passed a table is kept, together with that data, and counted as **skipped**. Running the purge again removes them.

**How long it takes.** Mostly it depends on how many rows it deletes. On a developer machine, with 200,000 users and 2 million audit events, a purge of 20% of the people took about a minute, and a purge of 90% of them (a filter set to a pilot group) about ten minutes. It reads each per-person table once, a batch at a time, so the time grows in step with the size of the database. It also writes transaction log for every row it deletes - around half a kilobyte on that test data, more where rows carry larger payloads. On a smaller Azure SQL service tier that log rate, not the CPU, sets the pace: a purge that removes tens of millions of rows can run for many hours there, and the imports slow down while it runs. Consider scaling the database up for the duration.

**Who can run it.** Anyone with the Administration permission (`Portal.Administration`); it doesn't need See PII. Each purge records who started it.

**Logs.** Each purge logs its progress to the web app's Application Insights as `traces`, and a failure as an `exception` too, with the purge's number and counts. It also records a `UserScopePurge` custom event when it starts and when it ends or stops, with who started it, the outcome and the counts - a record of every purge that lasts after the page has forgotten it. None of these name anyone the purge removed.

**Where it keeps its progress.** Nowhere in the analytics database, which holds reporting data only, so there is no database upgrade for this feature. While a purge runs, the list of people it is removing exists only in the purge's own database session, and the one-at-a-time rule is a lock held by that session; both disappear with it. The purge's record - progress, counts, who started it - is kept in the solution's runtime state table, `AnalyticsState`, in its Azure Storage account (partition `UserScopePurge`), where a finished purge's record stays for 90 days. A deployment with no Storage connection string keeps the record in the web app's memory instead, and the page says so: there a restart stops a running purge rather than resuming it, and with several web app instances only the one running the purge shows its progress.

---

[Return to Web Portal](Web%20Portal) · [All topics in this guide](Web%20Portal#guide-topics)

[Previous: Portal Administration](Portal%20Administration)
