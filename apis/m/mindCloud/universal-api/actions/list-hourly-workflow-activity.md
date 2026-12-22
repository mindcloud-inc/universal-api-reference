# MindCloud: List Hourly Workflow Activity



```
POST https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/list-hourly-workflow-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MindCloud `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/list-hourly-workflow-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/list-hourly-workflow-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowId` | list<string> | no | Only rows of this workflow. Example: `Wq3kZ8pLx2Nb`. |
| `from` | string | no | First hour of the window: an ISO 8601 date-time with a zone, or YYYY-MM-DD (midnight UTC). Defaults to 23 hours before the last hour. Example: `2026-12-01T00:00:00Z`. |
| `to` | string | no | Last hour of the window, included: an ISO 8601 date-time with a zone, or YYYY-MM-DD (the whole UTC day). Defaults to the current hour. A window covers at most 7 days. Example: `2026-12-02T15:00:00Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "failedRuns": 1,
      "hour": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "recordsCreated": 1,
      "recordsDeleted": 1,
      "recordsRead": 1,
      "recordsUpdated": 1,
      "runs": 1,
      "tasks": 1,
      "workflowId": "string",
      "workflowName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date | The UTC day of that hour (YYYY-MM-DD). |
| `failedRuns` | number | How many of those runs failed. |
| `hour` | date | The UTC hour the runs started, as the start of that hour. |
| `id` | string | A stable key for this row: one workflow in one hour. |
| `recordsCreated` | number | Records those runs logged as created. |
| `recordsDeleted` | number | Records those runs logged as deleted. |
| `recordsRead` | number | Records those runs logged as read. |
| `recordsUpdated` | number | Records those runs logged as updated. |
| `runs` | number | Runs of the workflow that started that hour, runs still going included. |
| `tasks` | number | Tasks those runs used, counted as Get Workflow Usage bills them. |
| `workflowId` | string | The workflow. |
| `workflowName` | string | The workflow's current name. |

## Native endpoint

Through the native MindCloud API, this operation is `GET /v2/workflow-activity/hourly` (base URL `https://connect.mindcloud.co`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-hourly-workflow-activity.md) for the provider-specific parameters and requirements.

