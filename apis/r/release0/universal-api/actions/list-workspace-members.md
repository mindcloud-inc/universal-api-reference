# Release0: List Workspace Members

Retrieves members of a Release0 workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/release0/actions/list-workspace-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Release0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/release0/actions/list-workspace-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/release0/actions/list-workspace-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `workspaceId` | string | yes | The workspace ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "role": "string",
      "user": {
        "email": "ava@example.com",
        "image": "string",
        "name": "Ava Chen"
      },
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `role` | string |  |
| `user.email` | string |  |
| `user.image` | string |  |
| `user.name` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Release0 API, this operation is `GET /v1/workspaces/:workspaceId/members` (base URL `https://release0.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspace-members.md) for the provider-specific parameters and requirements.

