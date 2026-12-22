# Ringg AI: List Workspace Users

Retrieves workspace users from Ringg AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/list-workspace-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ringg AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/list-workspace-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/list-workspace-users/run', {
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
      "workspaceUsers": [
        {
          "email": "ava@example.com",
          "id": "string",
          "inviteStatus": "string",
          "role": "string",
          "username": "Ava Chen"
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
| `workspaceUsers` | array<object> |  |
| `workspaceUsers[].email` | string |  |
| `workspaceUsers[].id` | string |  |
| `workspaceUsers[].inviteStatus` | string |  |
| `workspaceUsers[].role` | string |  |
| `workspaceUsers[].username` | string |  |

## Native endpoint

Through the native Ringg AI API, this operation is `GET /workspace/users` (base URL `https://prod-api.ringg.ai/ca/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-workspace-users.md) for the provider-specific parameters and requirements.

