# <img src="https://images.mindcloud.co/apps/icons/page-pixels_1773843857349.png" alt="PagePixels logo" width="28" height="28"> PagePixels: Universal API

Capture, schedule, and analyze website screenshots and domain data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pagePixels/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pagepixels.com
- **Vendor API docs:** https://pagepixels.com/app/screenshots-api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Limits](actions/get-account-limits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/get-account-limits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Account Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Limits](actions/get-account-limits.md) | read |  |

### Change Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List All Change Notifications](actions/list-all-change-notifications.md) | read |  |
| [List Change Notifications](actions/list-change-notifications.md) | read |  |

### Real Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Real Locations](actions/list-real-locations.md) | read |  |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Screenshot](actions/capture-screenshot.md) | read |  |
| [Get Screenshots From Configuration](actions/get-screenshots-from-configuration.md) | read |  |
| [List All Screenshots](actions/list-all-screenshots.md) | read |  |

### Screenshot Capture

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Next Scheduled Screenshot](actions/capture-next-scheduled-screenshot.md) | create |  |

### Screenshot Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scheduled Screenshot](actions/create-scheduled-screenshot.md) | create |  |
| [Delete Screenshot Configuration](actions/delete-screenshot-configuration.md) | delete |  |
| [Get Screenshot Configuration](actions/get-screenshot-configuration.md) | read |  |
| [List Screenshot Configurations](actions/list-screenshot-configurations.md) | read |  |

### Screenshot Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Status](actions/get-job-status.md) | read |  |

### Website Domain Research Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website Domain Research Report](actions/get-website-domain-research-report.md) | read |  |

### Website Domain Research Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Website Domain Research Request](actions/create-website-domain-research-request.md) | create |  |
| [Get Website Domain Research Job Status](actions/get-website-domain-research-job-status.md) | read |  |
| [List All Website Domain Research Reports](actions/list-all-website-domain-research-reports.md) | read |  |

