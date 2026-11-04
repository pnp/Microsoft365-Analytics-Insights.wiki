The solution includes an ASP.NET **web portal** (the Web app service) that signs users in with Entra ID using OpenID Connect. For sign-in to work, Entra ID has to know — and trust — the URL it is allowed to send the authentication response back to. That trusted URL is the **reply URL**, shown in the Azure portal as a **Redirect URI**.

This step is part of [App registrations setup](App%20Registrations%20Setup). Configure it on the **runtime** app registration only — the installer app registration doesn't need reply URLs.

> **You need the web app's URL first.** The reply URL is the root address of the Azure App Service that hosts the web portal. If you haven't created that App Service yet you can come back to this step later — **but don't skip it**, or nobody will be able to sign in to the portal.

## All the redirect URIs at a glance

Register each one on the runtime app registration's **Web** platform, using your portal's HTTPS root URL (`https://contosoanalytics.azurewebsites.net` here is a synthetic example):

| Feature | Web redirect URI | Trailing slash? |
|---|---|---|
| Portal sign-in (always) | `https://contosoanalytics.azurewebsites.net/` | **Yes** |
| [Copilot Studio billing connection](Agent%20Costs%20Power%20Platform%20Access#consumption-connect-the-billing-administrator) (optional) | `https://contosoanalytics.azurewebsites.net/signin-agent-costs` | No |
| [Copilot credit history](Experimental%20Copilot%20Credit%20Connection#connection-permissions-and-setup) (preview, optional, off by default) | `https://contosoanalytics.azurewebsites.net/copilot-cost/callback` | No |

The two optional callbacks are needed only if you use those features, and they don't replace the sign-in URI.

## What the reply URL must be

For ordinary sign-in, register the **root URL of your App Service, over HTTPS, with a trailing slash**:

```text
https://<your-app-service-name>.azurewebsites.net/
```

A few things that commonly trip people up:

- **The trailing slash matters.** The app sends `https://<host>/` (with the slash) as its `redirect_uri`, and Entra ID matches redirect URIs **exactly**. If you register the URL without the trailing slash you'll get `AADSTS50011: The redirect URI ... does not match` at sign-in.
- **HTTPS only.** App Service serves HTTPS by default — don't register an `http://` URL.
- **Use your custom domain if you have one.** If users reach the site on a custom domain (for example `https://analytics.contoso.com/`), register that URL instead of — or in addition to — the `*.azurewebsites.net` one. It must match whatever you set as the `WebAppURL` app setting on the web app (see the [Configuration reference](Configuration%20Reference)).
- **This one URL also covers sign-out.** The app uses the same root URL as its post-logout redirect, so you don't need a separate entry for signing out.

<a id="optional-billing-callback-in-the-upcoming-release"></a>
### Optional billing callback

If enabling the [Copilot Studio billing connection](Agent%20Costs%20Power%20Platform%20Access#consumption-connect-the-billing-administrator), **also** register:

```text
https://contosoanalytics.azurewebsites.net/signin-agent-costs
```

This is a synthetic example. The server uses **`WebAppURL.TrimEnd('/') + "/signin-agent-costs"`**. Use **Web**, not SPA or mobile/desktop. Do not append a slash, hash route or query. Register the exact callback for each slot/custom domain/local instance; a hosted URI does not register a local port.

Keep the root URI: the billing callback is separate from portal sign-in and does not replace it. It is not needed if the optional connection is unused.

### Optional Copilot credit history callback

If you pilot [Copilot credit history (preview)](Experimental%20Copilot%20Credit%20Connection), **also** register:

```text
https://contosoanalytics.azurewebsites.net/copilot-cost/callback
```

The server builds it from the root of the `WebAppURL` app setting. As with the billing callback, use **Web**, with no trailing slash, query or fragment, and keep the root sign-in URI. It is not needed while the preview is off.

> **Where to find the URL.** If you're using the installer, it's shown in the configuration wizard:
>
> ![App Service URL in the installer](media/installer-app-service-url.png)
>
> If you deployed manually, copy the **Default domain** / URL from the App Service **Overview** blade in the Azure portal. It's also the value of the `WebAppURL` app setting.

## Add the reply URL

1. In the Azure portal, open the **runtime** app registration and go to **Authentication**.
2. Click **Add a platform** and choose **Web**.

    > Choose **Web**, not **Single-page application** — the admin site is a server-side (confidential-client) app.

    Follow [configure a redirect URI](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-redirect-uri) for the **Web** platform; do not convert the registration to an SPA.

3. Under **Redirect URIs**, enter your App Service root URL — HTTPS, with the trailing slash — as described above. Leave **Front-channel logout URL** blank.

    Compare the complete URI character-for-character, including scheme, hostname, path, and trailing slash. Never copy a demo hostname into a live registration.

4. Under **Implicit grant and hybrid flows**, tick **ID tokens (used for implicit and hybrid flows)**.

    The website uses hybrid `code id_token`, so **ID tokens** must be enabled. **Access tokens** is not required for the server-side code redemption used by optional Teams/billing connections.


5. Click **Configure** (or **Save**) to store the changes.

If a **Web** platform already exists on the app registration, you don't need to add another one — just add the redirect URI to the existing platform and make sure **ID tokens** is ticked.

## Multiple environments

If several deployments share a runtime registration, add each deployment's exact root URI and, where used, its separate `/signin-agent-costs` and `/copilot-cost/callback` callbacks under **Web**. Root URIs have a trailing slash; the callbacks do not. Role assignments and delegated consent are also shared by that registration.

## Verify

Browse to the root URL of your App Service. You should be redirected to the Microsoft sign-in page and, after signing in, land back on the admin website.

If sign-in fails with **`AADSTS50011` (redirect URI mismatch)**, the registered reply URL doesn't exactly match what the app sent. Re-check for:

- a missing (or extra) **trailing slash**,
- `http` vs `https`,
- a custom domain the app uses but that isn't registered,
- a typo in the host name.

The reply URL you register here must match the web app's `WebAppURL` app setting exactly. You can validate the runtime configuration end to end from the installer — see [Testing Runtime application](App%20Registrations%20Setup#testing-runtime-application).
