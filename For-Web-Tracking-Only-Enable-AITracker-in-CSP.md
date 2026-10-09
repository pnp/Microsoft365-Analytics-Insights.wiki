# Enable CSP for AITracker (web tracking)

If SharePoint's enforced **Content Security Policy (CSP)** blocks an AITracker script source, that script cannot collect web traffic. Verify the actual blocked source rather than disabling CSP or assuming a report-only warning is an enforced block.

> Web tracking (the AITracker script) is deployed as part of [installation](Deployment%20Guidance); this page covers only the CSP allowance it needs. For what web tracking collects, see [What data is collected](Data%20Collection).

## Check and allow the intended source

1. Open a targeted SharePoint page and its browser **Console** and **Network** tools. Confirm the tracker is installed and identify any CSP-refused **script URL**.
2. Have a SharePoint administrator open **SharePoint admin center → Advanced → Script sources**.
3. Select **Add source**, enter the approved precise HTTPS script source (or the approved directory expression with its trailing slash), then save. Use the real deployment value privately; a synthetic shape is `https://contoso.sharepoint.com/<tracker-path>/AITracker.js`.
4. Avoid overly broad `*` expressions or attempts to permit unsafe inline/eval behavior. SPFx package-hosted assets and externally loaded dependencies have different trust paths; follow Microsoft's reference for the actual source.
5. Reload the page and verify a successful script request, no enforced violation for it, and subsequent client telemetry. A Console **report-only** warning is not proof that execution was blocked.

## Verify end to end

- [ ] The expected AITracker script is loaded on a targeted page.
- [ ] Its source is permitted under the effective policy.
- [ ] Browser telemetry can reach Application Insights; private ingestion also needs the client's network/DNS path.
- [ ] The importer subsequently writes the enabled web-traffic facts, allowing for its cycle.

If the script loads but facts remain absent, follow [web tracking/config](Manual%20Install%20Web%20Tracking%20and%20Config) and [Troubleshooting](Troubleshooting), not a blanket CSP bypass.

More information: [Managing the Content Security Policy rules in SharePoint Online](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/content-securty-policy-trusted-script-sources#managing-the-content-security-policy-rules-in-sharepoint-online).
