# <img src="https://images.mindcloud.co/apps/icons/headless-testing-icon_1776092551601.png" alt="Headless Testing logo" width="28" height="28"> Headless Testing: Universal API

TestingBot API integration for managing testing resources over the documented REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/headlessTesting/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 59
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://headlesstesting.com
- **Vendor API docs:** https://testingbot.com/support/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/headlessTesting/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (59)

### Available Device

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Devices](actions/list-available-devices.md) | read | Retrieves available devices from Headless Testing. |

### Browser

| Action | Operation | Description |
| --- | --- | --- |
| [List Browsers](actions/list-browsers.md) | read | Retrieves browsers from Headless Testing. |

### Build

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Build](actions/delete-build.md) | delete | Deletes a build from Headless Testing. |
| [Get Build](actions/get-build.md) | read | Retrieves a build from Headless Testing. |
| [List Builds](actions/list-builds.md) | read | Retrieves builds from Headless Testing. |

### Codeless Suite

| Action | Operation | Description |
| --- | --- | --- |
| [Create Codeless Suite](actions/create-codeless-suite.md) | create | Creates a codeless suite in Headless Testing. |
| [Delete Codeless Suite](actions/delete-codeless-suite.md) | delete | Deletes a codeless suite from Headless Testing. |
| [Get Codeless Suite](actions/get-codeless-suite.md) | read | Retrieves a codeless suite from Headless Testing. |
| [List Codeless Suites](actions/list-codeless-suites.md) | read | Retrieves codeless suites from Headless Testing. |

### Codeless Suite Browser

| Action | Operation | Description |
| --- | --- | --- |
| [Get Suite Browsers](actions/get-suite-browsers.md) | read | Retrieves browser assignments for a codeless suite from Headless Testing. |

### Codeless Suite Browser Update

| Action | Operation | Description |
| --- | --- | --- |
| [Update Suite Browsers](actions/update-suite-browsers.md) | update | Updates browser assignments for a codeless suite in Headless Testing. |

### Codeless Suite Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run Codeless Suite](actions/run-codeless-suite.md) | create | Runs a codeless suite in Headless Testing. |

### Codeless Suite Test

| Action | Operation | Description |
| --- | --- | --- |
| [List Suite Tests](actions/list-suite-tests.md) | read | Retrieves tests in a codeless suite from Headless Testing. |
| [Remove Test From Suite](actions/remove-test-from-suite.md) | delete | Removes a test from a codeless suite in Headless Testing. |

### Codeless Suite Test Add

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tests To Suite](actions/add-tests-to-suite.md) | create | Adds tests to a codeless suite in Headless Testing. |

### Codeless Test

| Action | Operation | Description |
| --- | --- | --- |
| [Create Codeless Test](actions/create-codeless-test.md) | create | Creates a codeless test in Headless Testing. |
| [Delete Codeless Test](actions/delete-codeless-test.md) | delete | Deletes a codeless test from Headless Testing. |
| [Get Codeless Test](actions/get-codeless-test.md) | read | Retrieves a codeless test from Headless Testing. |
| [List Codeless Tests](actions/list-codeless-tests.md) | read | Retrieves codeless tests from Headless Testing. |
| [Update Codeless Test](actions/update-codeless-test.md) | update | Updates a codeless test in Headless Testing. |

### Codeless Test Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Create Codeless Test Alert](actions/create-codeless-test-alert.md) | create | Creates a codeless test alert in Headless Testing. |
| [Update Codeless Test Alert](actions/update-codeless-test-alert.md) | update | Updates a codeless test alert in Headless Testing. |

### Codeless Test Browser

| Action | Operation | Description |
| --- | --- | --- |
| [Get Test Browsers](actions/get-test-browsers.md) | read | Retrieves browser assignments for a codeless test from Headless Testing. |

### Codeless Test Browser Update

| Action | Operation | Description |
| --- | --- | --- |
| [Update Test Browsers](actions/update-test-browsers.md) | update | Updates browser assignments for a codeless test in Headless Testing. |

### Codeless Test Report

| Action | Operation | Description |
| --- | --- | --- |
| [Create Codeless Test Report](actions/create-codeless-test-report.md) | create | Creates a codeless test report in Headless Testing. |
| [Update Codeless Test Report](actions/update-codeless-test-report.md) | update | Updates a codeless test report in Headless Testing. |

### Codeless Test Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run Codeless Test](actions/run-codeless-test.md) | create | Runs a codeless test in Headless Testing. |

### Codeless Test Run Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Run All Codeless Tests](actions/run-all-codeless-tests.md) | create | Runs all codeless tests in Headless Testing. |

### Codeless Test Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Schedule Codeless Test](actions/schedule-codeless-test.md) | create | Schedules a codeless test in Headless Testing. |

### Codeless Test Step

| Action | Operation | Description |
| --- | --- | --- |
| [List Test Steps](actions/list-test-steps.md) | read | Retrieves steps for a codeless test from Headless Testing. |

### Codeless Test Step Update

| Action | Operation | Description |
| --- | --- | --- |
| [Update Test Steps](actions/update-test-steps.md) | update | Updates steps for a codeless test in Headless Testing. |

### Codeless Test Stop

| Action | Operation | Description |
| --- | --- | --- |
| [Stop Running Codeless Test](actions/stop-running-codeless-test.md) | update | Stops a running codeless test in Headless Testing. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device](actions/get-device.md) | read | Retrieves a device from Headless Testing. |
| [List Devices](actions/list-devices.md) | read | Retrieves devices from Headless Testing. |

### Ip Range

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Ranges](actions/get-ip-ranges.md) | read | Retrieves IP ranges from Headless Testing. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Test Job](actions/get-test-job.md) | read | Retrieves a test job from Headless Testing. |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Screenshot](actions/create-screenshot.md) | create | Creates a screenshot job in Headless Testing. |
| [Get Screenshot](actions/get-screenshot.md) | read | Retrieves a screenshot job from Headless Testing. |
| [List Screenshots](actions/list-screenshots.md) | read | Retrieves screenshot jobs from Headless Testing. |

### Storage File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Storage File](actions/delete-storage-file.md) | delete | Deletes a storage file from Headless Testing. |
| [Get Storage File](actions/get-storage-file.md) | read | Retrieves a storage file from Headless Testing. |
| [List Storage Files](actions/list-storage-files.md) | read | Retrieves storage files from Headless Testing. |
| [Update Storage File](actions/update-storage-file.md) | update | Updates a storage file in Headless Testing. |
| [Upload Storage File](actions/upload-storage-file.md) | create | Uploads a storage file to Headless Testing. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Info](actions/get-team-info.md) | read | Retrieves team information from Headless Testing. |

### Team User

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team User](actions/create-team-user.md) | create | Creates a team user in Headless Testing. |
| [Get Team User](actions/get-team-user.md) | read | Retrieves a team user from Headless Testing. |
| [List Team Users](actions/list-team-users.md) | read | Retrieves team users from Headless Testing. |
| [Update Team User](actions/update-team-user.md) | update | Updates a team user in Headless Testing. |

### Team User Credential Reset

| Action | Operation | Description |
| --- | --- | --- |
| [Reset Team User Credentials](actions/reset-team-user-credentials.md) | update | Resets a team user's credentials in Headless Testing. |

### Test

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Test](actions/delete-test.md) | delete | Deletes a test from Headless Testing. |
| [Get Test](actions/get-test.md) | read | Retrieves a test from Headless Testing. |
| [List Tests](actions/list-tests.md) | read | Retrieves tests from Headless Testing. |
| [Update Test](actions/update-test.md) | update | Updates a test in Headless Testing. |

### Test Stop Result

| Action | Operation | Description |
| --- | --- | --- |
| [Stop Test](actions/stop-test.md) | update | Stops a running test in Headless Testing. |

### Tunnel

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Tunnel](actions/delete-tunnel.md) | delete | Deletes a tunnel from Headless Testing. |
| [List Tunnels](actions/list-tunnels.md) | read | Retrieves tunnels from Headless Testing. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves user information from Headless Testing. |
| [Update User Info](actions/update-user-info.md) | update | Updates user information in Headless Testing. |

