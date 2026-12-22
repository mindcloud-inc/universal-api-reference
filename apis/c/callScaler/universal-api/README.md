# <img src="https://images.mindcloud.co/apps/icons/call-scaler_1776881100120.png" alt="CallScaler logo" width="28" height="28"> CallScaler: Universal API

Track, route, and analyze phone calls

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/callScaler/latest
- **Category:** Support / Contact Center
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://callscaler.com
- **Vendor API docs:** https://callscaler.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Calls](actions/list-calls.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callScaler/actions/list-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Lookup Calls](actions/batch-lookup-calls.md) | read | Finds calls in CallScaler by batch lookup. |
| [Get Call](actions/get-call.md) | read | Retrieves a call from CallScaler. |
| [Get Call Transcription](actions/get-call-transcription.md) | read | Retrieves a call transcription from CallScaler. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from CallScaler. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Export Calls CSV](actions/export-calls-csv.md) | read | Downloads a calls CSV export from CallScaler. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Add Number Group Members](actions/add-number-group-members.md) | update | Updates a number group in CallScaler by adding members. |
| [Create Number Group](actions/create-number-group.md) | create | Creates a number group in CallScaler. |
| [Delete Number Group](actions/delete-number-group.md) | delete | Deletes a number group from CallScaler. |
| [List Number Groups](actions/list-number-groups.md) | read | Retrieves number groups from CallScaler. |
| [Remove Number Group Member](actions/remove-number-group-member.md) | delete | Deletes a number group member from CallScaler. |
| [Update Number Group](actions/update-number-group.md) | update | Updates a number group in CallScaler. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Number Pool](actions/create-number-pool.md) | create | Creates a number pool in CallScaler. |
| [Get Number](actions/get-number.md) | read |  |
| [Get Number Pool](actions/get-number-pool.md) | read | Retrieves a number pool from CallScaler. |
| [List Number Group Members](actions/list-number-group-members.md) | read | Retrieves number group members from CallScaler. |
| [List Number Pools](actions/list-number-pools.md) | read | Retrieves number pools from CallScaler. |
| [List Numbers](actions/list-numbers.md) | read | Retrieves numbers from CallScaler. |
| [Purchase Number](actions/purchase-number.md) | create | Creates a purchased number in CallScaler. |
| [Release Number](actions/release-number.md) | delete | Deletes a number from CallScaler. |
| [Search Available Numbers](actions/search-available-numbers.md) | read | Finds available numbers in CallScaler. |
| [Update Number](actions/update-number.md) | update | Updates a number in CallScaler. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Download Call Recording](actions/download-call-recording.md) | read | Downloads a call recording from CallScaler. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Analytics](actions/get-call-analytics.md) | read | Retrieves call analytics from CallScaler. |
| [Get Number Group Bulk Stats](actions/get-number-group-bulk-stats.md) | read | Retrieves number group bulk stats from CallScaler. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call Flow](actions/create-call-flow.md) | create | Creates a call flow in CallScaler. |
| [Delete Call Flow](actions/delete-call-flow.md) | delete | Deletes a call flow from CallScaler. |
| [Get Call Flow](actions/get-call-flow.md) | read | Retrieves a call flow from CallScaler. |
| [List Call Flow Versions](actions/list-call-flow-versions.md) | read | Retrieves call flow versions from CallScaler. |
| [List Call Flows](actions/list-call-flows.md) | read | Retrieves call flows from CallScaler. |
| [Update Call Flow](actions/update-call-flow.md) | update | Updates a call flow in CallScaler. |

