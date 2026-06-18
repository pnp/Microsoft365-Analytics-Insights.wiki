# Enable CSP for AITracker (web tracking)

If you are tracking SharePoint web traffic via **AITracker**, you must allow the deployed AITracker script files in your SharePoint Online **Content Security Policy (CSP)**. Otherwise the browser blocks them and **no web-traffic data is collected**.

> Web tracking (the AITracker script) is deployed as part of [installation](Deployment%20Guidance); this page covers only the CSP allowance it needs. For what web tracking collects, see [What data is collected](Data%20Collection).

Add the AITracker script source to the CSP **trusted script sources** in the SharePoint admin center:

<img width="489" height="415" alt="SharePoint CSP trusted script sources" src="https://github.com/user-attachments/assets/a2046baf-6456-4043-9add-7a28ab0de403" />

More information: [Managing the Content Security Policy rules in SharePoint Online](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/content-securty-policy-trusted-script-sources#managing-the-content-security-policy-rules-in-sharepoint-online).
