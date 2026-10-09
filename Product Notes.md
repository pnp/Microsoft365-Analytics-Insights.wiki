Behavioural notes on how parts of the system are expected to work — referenced from the [Troubleshooting](Troubleshooting) and [Configuration reference](Configuration%20Reference) pages. This currently covers how SharePoint **page metadata** is collected client-side and refreshed server-side. For the data itself, see [What data is collected](Data%20Collection).

## Page Metadata Updates

As part of the client-side scripts to track page-views, the JavaScript components are also responsible for collecting SPO page metadata when a page is visited.
Collection is done client-side to avoid having to crawl sites from the server which would require extra permissions to manage aside from the client-side deployment. However, the downside of having crawling done via client-side deployment is we need to throttle updates, as every visiting client is responsible for providing those updates.

AITracker collects pages considered new to that browser's metadata cache: not visited within the configured cadence (24 hours by default). **`AITrackerPagesMetadataUploaded` is local storage**, not a cookie. Inspect it under Developer Tools → Application/Storage → Local storage for the site's origin; keep actual URLs/property values out of public captures.

The process is two-step:

1. Client-side: Detect page navigation. If the page metadata has not be recently updated, load metadata: likes, comments, page properties. Send as an Application Insights "custom event" with name `PageMetadataUpdate`.
2. Server-side: many browsers can send updates, so SQL metadata is refreshed only when `file_last_refreshed` is absent or older than the configured cadence.

### Client-Side Collection


This client-side data tells the tracker for which pages in which lists we’ve read & sent page-properties to Application Insights for.

To avoid flooding the SharePoint Online API to load page info and Application Insights to send page info to the importer, the script implements these throttling controls.

*Note: page property values over 1000 characters in length are discarded, as some properties are very long in length.*

### Server-Side Updates
Finally, regardless on the updates sent to App Insights, on the server-side, pages are only updated that either haven’t been updated or were updated over a day ago (URL field "file_last_refreshed").

![Page update process](media/page_updates_process.jpg)

The older diagram's “cookie” label means the browser's **local-storage cache** described above; it is not an HTTP cookie or proof of a fresh update on every visit.

This is all designed so the system can scale with lots of users/pages, without causing performance problems or too much cost for Application Insights.

All the above does mean however, that if you’re testing with just a couple of users browsing a site, page metadata can take a while to appear in the database (up to the configured refresh cadence) — that's expected behaviour from the throttling, not a fault.

## Configuring Update Cadence

You can configure the cadence for updates by adding an environment variable `MetadataRefreshMinutes` to your importer configuration ([app service](https://learn.microsoft.com/en-us/azure/app-service/configure-common?tabs=portal#configure-app-settings) for example).

AITracker.js will attempt to read this configured value & more from the deployed app-service API on start-up, but default to 24 hours until it has successfully read this value.

_Important_: this import configuration is also cached locally with a local browser storage setting called `AITrackerConfig`, for the same number of minutes that `MetadataRefreshMinutes` is set to.
