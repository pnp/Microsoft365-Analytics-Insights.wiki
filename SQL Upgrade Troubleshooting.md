[Troubleshooting](Troubleshooting) → **SQL Upgrade Troubleshooting**

## Misc Errors

### "You don't have access to this database" when querying the SQL database yourself

You sign in to the Azure portal's **Query Editor** (or SSMS / Azure Data Studio) with Microsoft Entra ID, authentication succeeds, and then:

> **You don't have access to this database.** Your account (…) was authenticated successfully, but it doesn't have permission to access this database. Ask a database administrator to grant you access.

**This is expected on a new Entra-only install, and it is not a database-permissions problem.** The message is misleading: your sign-in really did succeed. The cause is that Azure allows exactly **one** Microsoft Entra administrator per SQL server, and the installer makes that administrator **its own service principal** — the identity that applies schema upgrades. Nobody can sign in interactively as a service principal, so no *person* has access until one is granted.

The solution itself keeps working: interactive administrator access is separate from the identities the solution uses, and the App Service and Automation account authenticate as themselves. (If importing is *also* failing, that is a different problem — check the installer log for contained-user grant errors.)

**Fix:** in the installer, open **Azure Config → SQL database users…**, add yourself (or a security group), and run the installer again. It signs in as the server's Entra administrator and creates a contained database user for you, granted `db_owner`. Step-by-step with screenshots: [Security Model → Give yourself access to query the database](SQL%20Entra%20Access#give-yourself-access-to-query-the-database).

> **Do not fix this with SQL server → Settings → Microsoft Entra ID → Set admin.** Azure permits only one Entra administrator per server, so assigning yourself *replaces* the installer's service principal, and your next upgrade fails with `Login failed for user '<token-identified principal>'`. See the next entry if you have already done it.

### Upgrade fails with "Login failed for user '\<token-identified principal\>'"

The install reaches the SQL connectivity test and stops:

```
Error testing SQL connection to 'contosoanalytics.database.windows.net':
'Login failed for user '<token-identified principal>'.'
```

**This is an authorisation failure, not a firewall or network problem**, and the error deliberately names no principal — SQL Server does not reveal which token identity it rejected.

The usual cause is that the SQL server's Microsoft Entra administrator was reassigned to a named person after the deployment was installed. Azure permits only one administrator per server, so that **replaced** the installer's service principal, and it can no longer sign in to apply schema upgrades. The install log line just above it tells you who the administrator is now:

```
SQL Server 'contosoanalytics' authentication: Microsoft Entra-only = True,
Microsoft Entra administrator = someone@contoso.com, SQL administrator login = present.
```

Note that **"SQL administrator login = present" does not help you here**: with Entra-only authentication enabled the server rejects SQL logins outright, so the administrator password in the installer is ignored. A SQL login probe against such a server returns `Login failed for user '…'. Reason: Azure Active Directory only authentication is enabled.`

**Fix, in order of preference:**

1. **Let the installer repair itself.** Running interactively, it offers to sign you in when SQL rejects it. Sign in with an account that *is* the server's current Entra administrator; it creates the contained database user it needs and the install continues. Your administrator assignment is left untouched, and later runs need no sign-in. A scripted/non-interactive run cannot do this and fails with the explanation instead.
2. **Put the installer's service principal back** as the server's Entra administrator (SQL server → Settings → Microsoft Entra ID), then grant people data access with **Azure Config → SQL database users** instead of by reassigning the administrator.
3. **Use a security group** as the administrator, containing both your administrators and the installer's service principal.

### Database Schema/Context Model Error

You may see this error:

*The model backing the 'SPOInsightsEntitiesContext' context has changed since the database was created.*

This is due to a mismatch between the solution binaries & the database; usually newer binaries running on an old schema.

The installer application can update the schema if needed & should be done when applying updates, with this option:

On the installer **Install** tab, select the database initialisation/upgrade step for the selected component build. Review the target database and the [upgrade checklist](Updating%20the%20solution) before running it.

This option will use the installer in the software sources (not the installer running the install) to initialise & upgrade the database schema. The installer calls a copy of itself.

The reason we use the "downloaded" installer is so we can be reasonably sure the installer has the same context model version as the web-jobs being uploaded & installed, so there will not be any mismatches.

#### Forcing Schema Updates

If you want to forcibly update a database to the same data-model as the installer itself, you can do so via this menu option:

Use the installer's database schema-update utility only with the intended stable release and an approved backup/maintenance window. This is not an instruction to enable automatic data-loss migrations or to recreate an existing database.

This window will perform the same operation as the proxy install, but in this installer instance.


>**Important**: only do this if you are absolutely certain the installer you are running is the right build.

---

[Return to Troubleshooting](Troubleshooting) · [All topics in this guide](Troubleshooting#guide-topics)

[Previous: User Import Troubleshooting](User%20Import%20Troubleshooting) · [Next: Storage Firewall Troubleshooting](Storage%20Firewall%20Troubleshooting)
