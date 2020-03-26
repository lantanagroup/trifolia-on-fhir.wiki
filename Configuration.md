The `default.json` file includes defaults that _can_ be overridden. The easiest way to override the defaults for a given installation is to create a `local.json` that specifies only the properties that you want to override.
| Property | Required? | Type | Description |
| -------- | --------- | ---- | ----------- |
| server.hostname | No | string (default: localhost) | The host name that the server should bind to (recommended "0.0.0.0") |
| server.port | No | number (default: 3333) | The port that the server should bind to |
| server.enableSecurity | Yes | boolean | Whether to enable additional security/permissions in ToF. Authentication is always required, but when this is disabled any logged-in user can access any resource in the system. When enabled, additional permissions take effect and users must have permissions to view/edit individual resources. |
| server.supportUrl | Yes | string | Where users should be redirected to when they click the "Request Support" button |
| server.googleAnalyticsCode | No | string | A google analytics code to track ToF usage at a specific installation |
| server.logFileName | No | string (default: logs/tof.log) | The path to the file that should store logs |
| server.logLevel | No | all or trace or warn or error (default: all) | The level of logging that should be reported |
| server.maxLogSizeKB | No | number (default: 1024) | The maximum size that each log file can have it in, before rolling to a new log file. |
| server.maxRequestSizeMegabytes | Yes | number (default: 50) | What the maximum requests size is allowed for the node.js server. This for requests from the browser to the ToF server. |
| server.latestIgPublisherPath | No | string (default: assets/ig-publisher/latest) | The location on the server where the latest version of the IG publisher should placed |
| server.bannerMessage | No | string | An optional message that can be displayed on all pages to users. |
| server.maxAsyncQueueRequests | No | number (default: 10) | The maximum number of asynchronous requests that can be made to the configured FHIR servers at a single time. Currently this is only using during import. May be applied to more locations in the future. |
| publish.queueLimit |  |  |  |
| publish.timeout |  |  |  |
| auth.clientId |  |  |  |
| auth.cscope |  |  |  |
| auth.logoutUrl |  |  |  |
| auth.issuer |  |  |  |
| auth.jwksUri |  |  |  |
| headerPropogation |  |  |  |
| github.clientId |  |  |  |
| github.secret |  |  |  |
| announcementService.type |  |  |  |
| announcementService.apiKey |  |  |  |
| announcementService.listId |  |  |  |
| fhir.nonEditableResource.RESOURCE_TYPE |  |  |  |
| fhir.publishedGuides |  |  |  |
| fhir.latestPublisher |  |  |  |
| fhir.publishedVersions |  |  |  |
| fhir.publishedVersions.version |  |  |  |
| fhir.publishedVersions.url |  |  |  |
| fhir.servers |  |  |  |
| fhir.servers.id |  |  |  |
| fhir.servers.name |  |  |  |
| fhir.servers.uri |  |  |  |
| fhir.servers.version |  |  |  |
| fhir.servers.short |  |  |  |
| fhir.servers.supportsSnapshot |  |  |  |
|  |