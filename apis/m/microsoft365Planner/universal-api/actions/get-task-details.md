# Microsoft 365 Planner: Get Task Details



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Planner/actions/get-task-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Planner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Planner/actions/get-task-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "01gzSlKkIUSUl6DF_EilrmQAKDhh"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Planner/actions/get-task-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "01gzSlKkIUSUl6DF_EilrmQAKDhh"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | Planner task ID whose details should be retrieved. Example: `01gzSlKkIUSUl6DF_EilrmQAKDhh`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checklist": {},
      "description": "string",
      "id": "string",
      "previewType": "string",
      "references": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checklist` | object |  |
| `description` | string |  |
| `id` | string |  |
| `previewType` | string |  |
| `references` | object |  |

## Native endpoint

Through the native Microsoft 365 Planner API, this operation is `GET /v1.0/planner/tasks/{{taskId}}/details` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task-details.md) for the provider-specific parameters and requirements.

