# Ringg AI: Get Workspace Numbers

Retrieves workspace numbers from Ringg AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-workspace-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ringg AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-workspace-numbers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-workspace-numbers/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "workspaceNumbers": [
        {
          "agent": {
            "agentDisplayName": "Ava Chen",
            "id": "string"
          },
          "callCount": 1,
          "createdAt": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "isInboundEnabled": true,
          "number": "string"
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
| `workspaceNumbers` | array<object> |  |
| `workspaceNumbers[].agent` | object |  |
| `workspaceNumbers[].agent.agentDisplayName` | string |  |
| `workspaceNumbers[].agent.id` | string |  |
| `workspaceNumbers[].callCount` | number |  |
| `workspaceNumbers[].createdAt` | date |  |
| `workspaceNumbers[].id` | string |  |
| `workspaceNumbers[].isInboundEnabled` | boolean |  |
| `workspaceNumbers[].number` | string |  |

## Native endpoint

Through the native Ringg AI API, this operation is `GET /workspace/numbers` (base URL `https://prod-api.ringg.ai/ca/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-workspace-numbers.md) for the provider-specific parameters and requirements.

