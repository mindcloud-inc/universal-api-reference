# Ringg AI: Get All User Workspaces

Retrieves user workspaces from Ringg AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-all-user-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ringg AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-all-user-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-all-user-workspaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "workspaces": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "credits": 1,
          "id": "string",
          "lockedCredits": 1,
          "name": "Ava Chen",
          "role": "string"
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
| `workspaces` | array<object> |  |
| `workspaces[].createdAt` | date |  |
| `workspaces[].credits` | number |  |
| `workspaces[].id` | string |  |
| `workspaces[].lockedCredits` | number |  |
| `workspaces[].name` | string |  |
| `workspaces[].role` | string |  |

## Native endpoint

Through the native Ringg AI API, this operation is `GET /workspace/all` (base URL `https://prod-api.ringg.ai/ca/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-user-workspaces.md) for the provider-specific parameters and requirements.

