# Clockify: Get Project Totals

Retrieves project totals for one project from Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-project-totals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-project-totals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "end": "string",
    "projectId": "string",
    "start": "string",
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-project-totals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "end": "string",
      "projectId": "string",
      "start": "string",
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
| `end` | string | yes |  |
| `projectId` | string | yes |  |
| `start` | string | yes |  |
| `workspaceId` | list<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignments": [
        [
          {}
        ]
      ],
      "clientName": "Ava Chen",
      "milestones": [
        [
          {}
        ]
      ],
      "projectArchived": true,
      "projectBillable": true,
      "projectColor": "string",
      "projectId": "string",
      "projectName": "Ava Chen",
      "totalHours": 1,
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignments[]` | array<object> |  |
| `assignments[].date` | date |  |
| `assignments[].hasAssignment` | boolean |  |
| `clientName` | string |  |
| `milestones[]` | array<object> |  |
| `milestones[].date` | date |  |
| `milestones[].id` | string |  |
| `milestones[].name` | string |  |
| `milestones[].projectId` | string |  |
| `milestones[].workspaceId` | string |  |
| `projectArchived` | boolean |  |
| `projectBillable` | boolean |  |
| `projectColor` | string |  |
| `projectId` | string |  |
| `projectName` | string |  |
| `totalHours` | number |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `GET workspaces/:workspaceId/scheduling/assignments/projects/totals/:projectId` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-totals.md) for the provider-specific parameters and requirements.

