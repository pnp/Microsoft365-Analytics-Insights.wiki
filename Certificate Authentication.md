Certificate authentication lets the **runtime** service principal authenticate to Microsoft Graph and the Office 365 Management APIs with an X.509 certificate held in Key Vault, instead of a client secret. The runtime downloads the certificate **including its private key** into the process for authentication; this is not a non-exportable Key Vault signing service. Protect certificate/secret access and the host accordingly. See the [Security & permissions model](Security%20Model) for the overall authentication model.

## How it works

- The certificate lives in **Key Vault**. Its private key is exposed to the App Service as a managed secret, so the runtime identity needs **Get** on both **certificates** and **secrets**.
- The certificate **subject and name must be `O365AdvancedAnalytics`** (`CN=O365AdvancedAnalytics`) — this is what the solution looks for and is not currently configurable.
- You switch it on with the **`UseClientCertificate=true`** app setting (see the [Configuration reference](Configuration%20Reference)); the `ClientSecret` value is then ignored.

## Prerequisites

- A deployed solution with a Key Vault (the installer creates one).
- Permission to manage certificates in that Key Vault (granted in the steps below).
- Access to the **runtime** app registration in Entra ID, to upload the certificate's public key.

## Configure runtime account Key Vault access

You can run the system with certificates instead of client secrets. Here’s how to set that up.

By default, no permissions are given for certificates in the key vault for any users – just service-accounts:

![A screenshot of a computer Description automatically generated](media/certificate-authentication-optional-configure-runtime-account-for-certificate-authentic.png)

We need to add permissions for the current user in Azure portal & the application identity for certificates (note: the installer now grants the runtime account `get` rights for certificates).

## Grant User Access to Key Vault

Go to vault access policies.

![A screenshot of a computer Description automatically generated](media/certificate-authentication-grant-user-access-to-key-vault.png)

Create a new policy for the current user to manage certificates:

![A screenshot of a computer Description automatically generated](media/certificate-authentication-grant-user-access-to-key-vault-2.png)

It’s up to you what permissions you give yourself; your user permissions aren’t used by the import web-jobs. Your permissions should include though the ability to upload/generate certificates.

![A screenshot of a computer Description automatically generated](media/certificate-authentication-grant-user-access-to-key-vault-3.png)

These are for your user only.

## Grant Runtime Account Read Permissions

In case you haven’t got the permissions configured already, allow the runtime account read access to certificates.

![A screenshot of a computer Description automatically generated](media/certificate-authentication-grant-user-access-to-key-vault.png)

We assume vault access policies are used.

![A screenshot of a computer Description automatically generated](media/certificate-authentication-grant-runtime-account-read-permissions.png)

Make sure `get` is selected:

![A screenshot of a document Description automatically generated](media/certificate-authentication-grant-runtime-account-read-permissions-2.png)

Click `Next` and `save` to apply the permission changes.

## Generate Certificate to Authenticate With

Create a new certificate to use for authentication. You can have Key Vault generate it for you, or use your own CA if you prefer that way.

>**Recommended**: give it a long validity as access to APIs will break when it expires until the configuration in the app service is manually updated with the new certificate.

![A screenshot of a computer Description automatically generated](media/certificate-authentication-generate-certificate-to-authenticate-with.png)

>**Important**: the subject-name and certificate name must be "**O365AdvancedAnalytics**" (CN=O365AdvancedAnalytics) as that’s what the solution expects. For now, this isn’t configurable.

Also note: the private key for the generated certificate is stored as a managed secret, so the app service identity will need secret get permission too.

Now open and download the public key:

![A screenshot of a computer Description automatically generated](media/certificate-authentication-generate-certificate-to-authenticate-with-2.png)

Take note of thumbprint:

![A screenshot of a computer Description automatically generated](media/certificate-authentication-generate-certificate-to-authenticate-with-3.png)

## Upload Public Key to Entra ID (Azure AD) Application

The corresponding public-key can now be used for the application registration. In "certificates" for the application registration:

![A close-up of a document Description automatically generated](media/certificate-authentication-upload-public-key-to-entra-id-azure-ad-application.png)

Verify thumbprint is the same as certificate stored in Key Vault.

## How to Enable Certificate Authentication

By default the system will use client-secret authentication. To force certificate authentication, add a setting "UseClientCertificate" with value "true" to the app service configuration and save. You can optionally remove the "ClientSecret" value too; with the 1st setting as "true", the secret is ignored.

Another mandatory setting to have is "WEBSITE_LOAD_USER_PROFILE" with value "1" so the app service can parse X509 certificates. [More information online](https://learn.microsoft.com/en-us/azure/app-service/reference-app-settings?tabs=kudu%2Cdotnet#build-automation).

## Verify the certificate is being used

Make sure the certificate is read successfully by checking the logs of the "Office365ActivityImport" job:

![A screenshot of a computer Description automatically generated](media/certificate-authentication-how-to-enable-certificate-authentication.png)

Here we see that the operation has failed because there’s no certificate in the key vault.

## Certificate Rotation

There is no automatic certificate rotation support. When renewing the certificate in Key Vault, upload the matching **new public key** to the runtime app registration, verify its thumbprint, and restart the website and WebJobs so their cached certificate is refreshed. Keep the previous public key during a planned overlap if needed; remove it only after the new credential works.

In the **upcoming release**, a delegated [Copilot Studio billing connection](Agent%20Costs#connect-a-billing-administrator) is encrypted using the runtime credential. Changing that encryption credential can require reconnecting the billing administrator; successful Microsoft 365 application authentication alone does not prove that saved delegated tokens can still be read.
