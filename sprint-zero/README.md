# MuleSoft QuickStart

This was intended to be a bare minimum Mulesoft solution to quickstart a project, however, it has expanded and now intended as a best-practice reference.

## Run Config

> See [SharePoint](https://v8lust.sharepoint.com/sites/HDC2/SitePages/EarthWatch.aspx) for environment variables.

add the following to the VM arguments

    -M-Danypoint.platform.gatekeeper=disabled -M-Dmule.verbose.exceptions=true

To enable logging to Datadog, include the following application arguments

    -M-DDD_HOST=DEV -M-DDD_SERVICE=mule-esb-dev -M-DDD_SOURCE=java -M-DDD_SITE=ap1.datadoghq.com -M-DDD_API_KEY=*************

To enable detailed logging, include

    -M-DLOG_LEVEL=DEBUG

Right-click the health-smoke-tests project and run as Mule Application with Maven. Test the

    http://localhost:8081/v1/esb/version

To execute the Postman collection (`devops/customLocal/mule.postman_collection.json`), set the global variables

    RELEASE_ID = RelID
    SEMVER = 1.0.19
