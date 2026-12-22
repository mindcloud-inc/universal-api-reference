# Clockify: Get Filtered Project Totals

Retrieves filtered project totals from Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-filtered-project-totals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-filtered-project-totals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "end": "2026-05-07T12:00:00.000Z",
    "start": "2026-05-07T12:00:00.000Z",
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-filtered-project-totals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "end": "2026-05-07T12:00:00.000Z",
      "start": "2026-05-07T12:00:00.000Z",
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `end` | date | yes |  |
| `page` | number | no |  |
| `pageSize` | number | no |  |
| `search` | string | no |  |
| `start` | date | yes |  |
| `statusFilter` | list | no | One of: `ALL`, `PUBLISHED`, `UNPUBLISHED`. |
| `workspaceId` | list<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[]` | array<object> |  |
| `items[].assignments[]` | array<object> |  |
| `items[].assignments[].date` | date |  |
| `items[].assignments[].hasAssignment` | boolean |  |
| `items[].clientName` | string |  |
| `items[].milestones[]` | array<object> |  |
| `items[].milestones[].date` | date |  |
| `items[].milestones[].id` | string |  |
| `items[].milestones[].name` | string |  |
| `items[].milestones[].projectId` | string |  |
| `items[].milestones[].workspaceId` | string |  |
| `items[].projectArchived` | boolean |  |
| `items[].projectBillable` | boolean |  |
| `items[].projectColor` | string |  |
| `items[].projectId` | string |  |
| `items[].projectName` | string |  |
| `items[].totalHours` | number |  |
| `items[].workspaceId` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `POST workspaces/:workspaceId/scheduling/assignments/projects/totals` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-filtered-project-totals.md) for the provider-specific parameters and requirements.

