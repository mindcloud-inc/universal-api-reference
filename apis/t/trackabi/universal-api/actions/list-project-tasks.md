# Trackabi: List Project Tasks

Retrieves tasks for a project from Trackabi.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-project-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trackabi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-project-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-project-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    },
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
| `projectId` | number | yes | The unique ID of the project. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "description": "string",
          "endDate": "string",
          "estimatedTime": "string",
          "id": 1,
          "name": "Ava Chen",
          "notBillable": "string",
          "parentTaskId": 1,
          "projectId": 1,
          "startDate": "string",
          "subtasksCount": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].description` | string |  |
| `[].endDate` | string |  |
| `[].estimatedTime` | string |  |
| `[].id` | number |  |
| `[].name` | string |  |
| `[].notBillable` | string |  |
| `[].parentTaskId` | number |  |
| `[].projectId` | number |  |
| `[].startDate` | string |  |
| `[].subtasksCount` | number |  |

## Native endpoint

Through the native Trackabi API, this operation is `GET /api/v1/projects/:projectId/tasks` (base URL `https://api.trackabi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-project-tasks.md) for the provider-specific parameters and requirements.

