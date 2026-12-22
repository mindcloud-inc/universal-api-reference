# ITM Platform: List Allocated Tasks For Sprint



```
POST https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/list-allocated-tasks-for-sprint/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ITM Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/list-allocated-tasks-for-sprint/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "sprintId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/list-allocated-tasks-for-sprint/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "sprintId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The ITM Platform project ID. |
| `sprintId` | string | yes | The ITM Platform sprint ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "details": "string",
      "id": 1,
      "jiraId": 1,
      "name": "Ava Chen",
      "no": "string",
      "projectId": 1,
      "status": {},
      "swimlane": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details` | string |  |
| `id` | number |  |
| `jiraId` | number |  |
| `name` | string |  |
| `no` | string |  |
| `projectId` | number |  |
| `status` | object |  |
| `swimlane` | object |  |

## Native endpoint

Through the native ITM Platform API, this operation is `GET /v2/Projects/{ProjectId}/AllocatedTasks/{SprintId}` (base URL `https://api.itmplatform.com/{{credentials.company}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-allocated-tasks-for-sprint.md) for the provider-specific parameters and requirements.

