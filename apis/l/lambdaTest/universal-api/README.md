# <img src="https://images.mindcloud.co/apps/icons/testmu-ai-logo_1774903249536.jpeg" alt="LambdaTest logo" width="28" height="28"> LambdaTest: Universal API

Manage LambdaTest web automation builds, sessions, tunnels, files, logs, concurrency, supported platforms, resolutions, geolocation IPs, and auto-heal test insights through the official LambdaTest Automation API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lambdaTest/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 47
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lambdatest.com
- **Vendor API docs:** https://www.lambdatest.com/support/api-doc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Builds](actions/list-builds.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lambdaTest/actions/list-builds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (47)

### Build

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Build](actions/delete-build.md) | delete | Deletes an existing build from LambdaTest. |
| [Get Build](actions/get-build.md) | read | Retrieves a build from LambdaTest. |
| [List Builds](actions/list-builds.md) | read | Retrieves builds from LambdaTest. |
| [Stop Build](actions/stop-build.md) | update | Stops a build in LambdaTest. |
| [Update Build](actions/update-build.md) | update | Updates an existing build in LambdaTest. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Pre-Run File](actions/delete-pre-run-file.md) | delete | Deletes a pre-run file from LambdaTest. |
| [Delete User File](actions/delete-user-file.md) | delete | Deletes a user file from LambdaTest. |
| [Download Pre-Run File](actions/download-pre-run-file.md) | read | Downloads a pre-run file from LambdaTest. |
| [Download User File](actions/download-user-file.md) | read | Downloads a user file from LambdaTest. |
| [List Pre-Run Files](actions/list-pre-run-files.md) | read | Retrieves pre-run files from LambdaTest. |
| [List User Files](actions/list-user-files.md) | read | Retrieves user files from LambdaTest. |
| [Upload Pre-Run File](actions/upload-pre-run-file.md) | create | Uploads a pre-run file to LambdaTest. |
| [Upload User File](actions/upload-user-file.md) | create | Uploads a user file to LambdaTest. |
| [Validate Pre-Run File](actions/validate-pre-run-file.md) | read | Checks whether a pre-run file is approved by LambdaTest. |

### File Extension

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File Extension](actions/delete-file-extension.md) | delete | Deletes a file extension from LambdaTest. |
| [List File Extensions](actions/list-file-extensions.md) | read | Retrieves file extensions from LambdaTest. |
| [Upload File Extension](actions/upload-file-extension.md) | create | Uploads a file extension to LambdaTest. |

### Geolocation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Geolocation IPs](actions/get-geolocation-i-ps.md) | read | Retrieves geolocation IPs from LambdaTest. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Concurrency](actions/get-organization-concurrency.md) | read | Retrieves organization concurrency from LambdaTest. |

### Platform

| Action | Operation | Description |
| --- | --- | --- |
| [List Platforms](actions/list-platforms.md) | read | Retrieves platforms from LambdaTest. |

### Resolution

| Action | Operation | Description |
| --- | --- | --- |
| [List Resolutions](actions/list-resolutions.md) | read | Retrieves platform resolutions from LambdaTest. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Session](actions/delete-session.md) | delete | Deletes an existing session from LambdaTest. |
| [Download Session Full HAR](actions/download-session-full-har.md) | read | Retrieves a session full HAR file from LambdaTest. |
| [Download Session Full HAR V2](actions/download-session-full-harv2.md) | read | Retrieves a session full HAR file v2 from LambdaTest. |
| [Download Session Network HAR](actions/download-session-network-har.md) | read | Retrieves a session network HAR file from LambdaTest. |
| [Download Session Network HAR V2](actions/download-session-network-harv2.md) | read | Retrieves a session network HAR file v2 from LambdaTest. |
| [Get Auto-Heal Test](actions/get-auto-heal-test.md) | read | Retrieves auto-healed commands for a test in LambdaTest. |
| [Get Session](actions/get-session.md) | read | Retrieves a session from LambdaTest. |
| [Get Session Command Logs](actions/get-session-command-logs.md) | read | Retrieves session command logs from LambdaTest. |
| [Get Session Command Logs V2](actions/get-session-command-logs-v2.md) | read | Retrieves session command logs v2 from LambdaTest. |
| [Get Session Console Logs](actions/get-session-console-logs.md) | read | Retrieves session console logs from LambdaTest. |
| [Get Session Console Logs V2](actions/get-session-console-logs-v2.md) | read | Retrieves session console logs v2 from LambdaTest. |
| [Get Session Exceptions](actions/get-session-exceptions.md) | read |  |
| [Get Session Network Logs](actions/get-session-network-logs.md) | read | Retrieves session network logs from LambdaTest. |
| [Get Session Network Logs V2](actions/get-session-network-logs-v2.md) | read | Retrieves session network logs v2 from LambdaTest. |
| [Get Session Screenshots](actions/get-session-screenshots.md) | read | Retrieves session screenshots from LambdaTest. |
| [Get Session Selenium Logs](actions/get-session-selenium-logs.md) | read | Retrieves session selenium logs from LambdaTest. |
| [Get Session Selenium Logs V2](actions/get-session-selenium-logs-v2.md) | read | Retrieves session selenium logs v2 from LambdaTest. |
| [Get Session Terminal Logs](actions/get-session-terminal-logs.md) | read |  |
| [Get Session Video](actions/get-session-video.md) | read | Retrieves a session video from LambdaTest. |
| [Get Test Exceptions](actions/get-test-exceptions.md) | read |  |
| [Get Test Video](actions/get-test-video.md) | read | Retrieves a test video from LambdaTest. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves sessions from LambdaTest. |
| [Stop Session](actions/stop-session.md) | update | Stops a session in LambdaTest. |
| [Update Session](actions/update-session.md) | update | Updates an existing session in LambdaTest. |

### Tunnel

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Tunnel](actions/delete-tunnel.md) | delete | Deletes an existing tunnel from LambdaTest. |
| [List Tunnels](actions/list-tunnels.md) | read | Retrieves tunnels from LambdaTest. |

