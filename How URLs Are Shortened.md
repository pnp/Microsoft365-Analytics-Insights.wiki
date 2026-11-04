This page is for anyone who reads the reports or queries the database and wonders why a stored link
can be shorter than the one that was clicked. It explains, in plain language, **which** web addresses
the solution shortens and **how**.

The solution records the web address (the **URL**) of every file, page and link it sees, so that
reports can group activity by location. Each address is kept in a field that holds **up to 850
characters**. Almost every real address is far shorter than that — but a handful are much longer, so
the solution **tidies them up before saving** so they fit.

The short version: ordinary oversized Teams links usually retain their page/file identity after the
transient token is removed. **The last-resort truncation case is lossy**: it can leave an incomplete
path and must not be described as an always-working link or an unaffected grouping key.

> Looking for the database / upgrade side of this (why the field is 850 characters, how the upgrade
> runs)? See **[URLs Full URL shrink upgrade](URLs%20Full%20URL%20Shrink%20Upgrade)**, one of the
> guides for [upgrading from an older build](Updating%20the%20solution#upgrading-from-an-older-build).

---

## Why is there a limit?

Storing each address in a fixed-size field lets the database **look links up quickly**, which keeps
reports fast even on very large tenants. The field also supports **every language** — including
non‑Latin scripts such as **Greek** — so an address like `…/Καλημέρα κόσμε.pdf` is stored exactly,
never garbled.

The limit is **850 characters**. To put that in perspective, a normal SharePoint or OneDrive link is
usually well under 200 characters.

## Which addresses are too long?

Overwhelmingly, these are **links opened from Microsoft Teams**.

When you open a SharePoint or OneDrive link from inside Teams, Teams adds a long **temporary tag** to
the end of the address (the part after the `?`). This tag — named `xsdata` — is often **600 to 1,100
extra characters** of computer gibberish. Real-world examples have been **1,200–1,500 characters**
long. The tag is:

- **temporary** — it is different every time the same file is opened, and
- **meaningless for analytics** — it tells us nothing about which file or page was used.

A few other things can occasionally make an address long (for example, "Safe Links" protection
wrapping, or very long filter lists tacked onto a page address), but the Teams tag is by far the most
common cause.

## How a long address is tidied up

The solution only does as much as it needs to. If an address already fits, it is **stored exactly as
it is**. If it is too long, it is shortened in this order, stopping as soon as it fits:

1. **Remove the temporary Teams tag.** The throwaway `xsdata` tag is stripped off the end. On its own,
   this brings the **large majority** of long links back under the limit.
2. **Keep just the page address.** If it is *still* too long, everything after the `?` (and any `#`
   bookmark) is dropped, leaving only the part that actually identifies the file or page. Nothing of
   analytic value lives in that trailing part.
3. **Trim to fit (last resort).** If even the plain path exceeds 850 characters, it is cut to fit.
   This prevents an over-length staging value, but the stored path may no longer open the original
   page and different long paths can share a prefix. Check the logged shortening/skipping evidence.

## An example

Here is a made-up (but realistic) Teams link to a file, before and after tidying. The values shown are
**illustrative only** — they are not from any real tenant.

**Before** — what Teams produces (about 1,300 characters):

```
https://contoso.sharepoint.com/sites/Marketing/Shared Documents/Καλημέρα κόσμε.pdf?web=1&xsdata=<≈1,000 characters of temporary Teams tag>&sdata=AbCd1234
```

**After step 1** — the temporary tag is removed, and it now comfortably fits (about 95 characters):

```
https://contoso.sharepoint.com/sites/Marketing/Shared Documents/Καλημέρα κόσμε.pdf?web=1&sdata=AbCd1234
```

If a link were somehow *still* too long, **step 2** would keep just the page address:

```
https://contoso.sharepoint.com/sites/Marketing/Shared Documents/Καλημέρα κόσμε.pdf
```

## What this means for you

- After ordinary token removal the retained path usually identifies the same file/page; do not
  rely on an **over-length bare path** being complete after truncation.
- You may notice that a stored link is **shorter than the one you originally clicked** — that is
  expected and intentional.
- Removing volatile tokens avoids unnecessary URL variants. Query/fragment removal or bare-path
  truncation can merge identities that differed there; they are not a universal lossless guarantee.
- **Non-English links are fully preserved** (e.g. Greek, and any other language).
- This tidying is applied wherever the solution records a link: **file and page activity**, **link
  clicks**, and **Copilot file references**.

## For administrators

The field described here is `dbo.urls.full_url`. Whenever the importer shortens or has to skip an
over‑long address, it writes a message to the logs naming the column and how long the value was, so
the event is easy to find and explain. The database-side change (converting the field to its current
size and indexing it) is covered in
**[URLs Full URL shrink upgrade](URLs%20Full%20URL%20Shrink%20Upgrade)**.
