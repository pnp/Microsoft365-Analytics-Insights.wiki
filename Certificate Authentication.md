Certificate authentication lets the **runtime** service principal authenticate to Microsoft Graph and the Office 365 Management APIs with an X.509 certificate held in Key Vault, instead of a client secret. The runtime downloads the certificate **including its private key** into the process for authentication; this is not a non-exportable Key Vault signing service. Protect certificate/secret access and the host accordingly. See the [Security & permissions model](Security%20Model) for the overall authentication model.

## How it works

- The certificate lives in **Key Vault**. Its private key is exposed to the App Service as a managed secret, so the runtime identity needs **Get** on both **certificates** and **secrets**.
- The certificate **subject and name must be `O365AdvancedAnalytics`** (`CN=O365AdvancedAnalytics`) — this is what the solution looks for and is not currently configurable.
- You switch Microsoft 365 application authentication to the certificate with **`UseClientCertificate=true`**. Do not assume every optional Azure backend ignores `ClientSecret`; see its own adapter requirements.

## Prerequisites

- A deployed solution with a Key Vault (the installer creates one).
- Permission to manage certificates in that Key Vault (granted in the steps below).
- Access to the **runtime** app registration in Entra ID, to upload the certificate's public key.

## Configure runtime account Key Vault access

You can run the system with certificates instead of client secrets. Here’s how to set that up.

By default, the vault grants certificate permissions only to the solution's service accounts, not to people.

We need to add permissions for the current user in Azure portal & the application identity for certificates (note: the installer now grants the runtime account `get` rights for certificates).

## Grant User Access to Key Vault

In the vault, open **Access policies** and select **Create**. Under **Certificate permissions**, select the permissions you need to upload or generate certificates, choose your own account as the principal, and create the policy. On a vault that uses the Azure RBAC permission model, assign yourself a certificate-management role such as **Key Vault Certificates Officer** at vault scope instead.

It’s up to you what permissions you give yourself; your user permissions aren’t used by the import web-jobs. Your permissions should include though the ability to upload/generate certificates. These are for your user only.

## Grant Runtime Account Read Permissions

In case you haven’t got the permissions configured already, allow the runtime account read access to certificates.

We assume vault access policies are used.

In the vault's **Access policies**, add a policy for the **Runtime enterprise application**. Follow [Key Vault access policies](https://learn.microsoft.com/en-us/azure/key-vault/general/assign-access-policy). A vault using the Azure RBAC permission model instead needs **Key Vault Certificate User** for the runtime app at vault scope, which the installer assigns on such vaults; don't add a second authorisation model.

Make sure **Get** is selected under both **Certificate permissions** and **Secret permissions**: the runtime downloads the certificate with its private key, which Key Vault serves as a secret.

Grant only the secret/certificate read operations required by this authentication path. A vault Contributor role alone does not grant access to its secret values.

Click `Next` and `save` to apply the permission changes.

## Generate Certificate to Authenticate With

Create a new certificate to use for authentication. You can have Key Vault generate it for you, or use your own CA if you prefer that way.

Choose validity/rotation overlap according to organisational credential policy, and alert before expiry. Renewal must be coordinated with the matching app-registration public key. In **Certificates → Generate/Import**, create the certificate under the required name below; see [create a Key Vault certificate](https://learn.microsoft.com/en-us/azure/key-vault/certificates/quick-create-portal).

>**Important**: the subject-name and certificate name must be "**O365AdvancedAnalytics**" (CN=O365AdvancedAnalytics) as that’s what the solution expects. For now, this isn’t configurable.

Also note: the private key for the generated certificate is stored as a managed secret, so the app service identity will need secret get permission too.

Open the certificate version, select **Download in CER format** for the public key, and privately record its thumbprint. Never publish or export the PFX/private key as part of the Entra upload.

## Upload Public Key to Entra ID (Azure AD) Application

The corresponding public key can now be added to the runtime app registration. Open its **Certificates & secrets** page, select **Certificates → Upload certificate**, and upload the `.cer` file you downloaded.

Verify thumbprint is the same as certificate stored in Key Vault.

## How to Enable Certificate Authentication

Set `UseClientCertificate=true` and save/restart the relevant processes. Before removing `ClientSecret`, review every enabled adapter: the released prompt-categorisation RBAC backend specifically uses `ClientSecretCredential`, even if Graph uses the certificate. Use a deliberate supported credential for each path, not a partially configured switch.

The **Teams calls import** also needs `ClientSecret`: its Graph subscription is created with the client secret, so a deployment without one has never had a working calls webhook. From Stable 1856 ([PR #768](https://github.com/pnp/Microsoft365-Analytics-Insights/pull/768)) the importer says so, with `[Calls Webhook] The Teams calls import needs the runtime app registration's client secret (app setting 'ClientSecret') …`. Keep `ClientSecret` while `Calls` is on, or switch the calls import off. See [Troubleshooting → The calls webhook no longer sends the client secret](Troubleshooting#the-calls-webhook-no-longer-sends-the-client-secret).

Another mandatory setting to have is "WEBSITE_LOAD_USER_PROFILE" with value "1" so the app service can parse X509 certificates. [More information online](https://learn.microsoft.com/en-us/azure/app-service/reference-app-settings?tabs=kudu%2Cdotnet#build-automation).

## Verify the certificate is being used

Check **Office365ActivityImporter** startup for successful certificate retrieval and a completed authorised import. A “certificate not found”/download failure is a failed check, not proof of success. Verify the exact name, current public-key thumbprint, vault permissions/network path and credential expiry; keep raw vault/account details private.

## Certificate Rotation

There is no automatic certificate rotation support. When renewing the certificate in Key Vault, upload the matching **new public key** to the runtime app registration, verify its thumbprint, and restart the website and WebJobs so their cached certificate is refreshed. Keep the previous public key during a planned overlap if needed; remove it only after the new credential works.

The delegated [Copilot Studio billing connection](Agent%20Costs%20Billing%20Connection#connect-a-billing-administrator) is encrypted using the runtime credential. Changing that encryption credential can require reconnecting the billing administrator; successful Microsoft 365 application authentication alone does not prove that saved delegated tokens can still be read.
