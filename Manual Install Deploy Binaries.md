> **Manual installation - stage 2 of 3.** Prev: [1. Azure resources](Manual%20Install%20Azure%20Resources) | [Overview](Installation-%E2%80%93-Manual-Setup) | Next: [3. Web tracking & config](Manual%20Install%20Web%20Tracking%20and%20Config)

## Publish Web-Jobs into App Service via FTP

Having prepared the web-jobs & the app-service, we need to upload them to the App Service we created via FTP in the steps above.

You’ll need to extract "Website.zip", "AppInsightsImporter.zip" and "Office365ActivityImporter.zip" as below:

![A screenshot of a computer Description automatically generated](media/manual-setup-publish-web-jobs-into-app-service-via-ftp.png)

Make sure there’s only one subdirectory per folder

![A screenshot of a computer Description automatically generated](media/manual-setup-publish-web-jobs-into-app-service-via-ftp-2.png)

Now we can upload the web-jobs & website to the app-service.

You’ll need the FTP details configured earlier otherwise most FTP details are on the "overview" screen for the app-service.

1. Open FTP site in an FTP upload tool (Windows Explorer normally works well enough).
    >**Note**: Username for FTP is the "sitename\\username" not just "username".
2. For web-jobs, in the directory `/site/wwwroot`, ensure the following exact directory structure exists:
    1. `/site/wwwroot/app_data/jobs/continuous/`.
        
        **Note**: by default, only `/site/wwwroot` exists in new app services, so you need to create `app_data/jobs/continuous` manually.
    2. In this folder, copy the web-job parent directories (make sure the web-job contents are directly in each web-job folder, and not in a sub-folder).

![A screenshot of a computer Description automatically generated](media/manual-setup-publish-web-jobs-into-app-service-via-ftp-3.png)

The web-jobs should be started automatically but verify this is the case from the app-service "web jobs" page in the Azure portal.

## Publish App Service Website

As above, we need to also upload the contents of the app-service website via FTP.

![A screenshot of a computer Description automatically generated](media/manual-setup-publish-app-service-website.png)

Extract the website zip (website.zip doesn’t have a nested folder at the time of writing).

Copy the contents of the zip into the `wwwroot` folder of the app-service.

![A screenshot of a computer Description automatically generated](media/manual-setup-publish-app-service-website-2.png)

Verify the website worked by visiting the app-service URL, after configuring the app service below. See [Verify](Verify) for how to verify the app-service.

## Configure App Service Connection Strings & App Settings

Finally, with everything prepared, we need to configure the app service with the same configuration used with the web-jobs before.

1. Configure settings for web-jobs.
    1. Open "configuration" section of app-service.
        1. Under "general settings" Make sure "always on" is enabled.

            ![A screenshot of a computer Description automatically generated](media/manual-setup-configure-app-service-connection-strings-app-settings.png)

    2. Configure "environment variables" from the [Configuration inventory](Installation-%E2%80%93-Manual-Setup#configuration-inventory). 

![A screenshot of a computer Description automatically generated](media/manual-setup-configure-app-service-connection-strings-app-settings-2.png)

Ignore any value not inside the red brackets (‘WEBSITE_NODE_DEFAULT_VERSION’ for example)

The app-service configuration is common for both web-jobs.

>**Note**: if you are using the installer with VNet integration enabled, the installer also adds the `WEBSITE_VNET_ROUTE_ALL=1` and `WEBSITE_DNS_SERVER=168.63.129.16` app settings. If you are configuring the app service manually behind a VNet with private endpoints, set these values yourself so the app service routes outbound traffic through the integration subnet and resolves the private DNS zones correctly.

---

**Next:** [Stage 3 - Web tracking and final configuration](Manual%20Install%20Web%20Tracking%20and%20Config).
