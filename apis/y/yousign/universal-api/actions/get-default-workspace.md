# Yousign: Get Default Workspace

Retrieves the default workspace from Yousign.

```
POST https://connect.mindcloud.co/v2/universal/apps/yousign/actions/get-default-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yousign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yousign/actions/get-default-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yousign/actions/get-default-workspace/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "default": true,
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "externalName": "Ava Chen",
      "id": "string",
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "users": [
        {
          "id": "string"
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
| `createdAt` | date | Workspace creation timestamp. |
| `default` | boolean | Whether this is the default workspace. |
| `deletedAt` | date | Workspace deletion timestamp, when present. |
| `externalName` | string | External workspace name, when present. |
| `id` | string | Workspace ID. |
| `name` | string | Workspace name. |
| `updatedAt` | date | Workspace last update timestamp. |
| `users[].id` | string | User ID associated with the workspace. |

## Native endpoint

Through the native Yousign API, this operation is `GET /workspaces/default` (base URL `https://api-sandbox.yousign.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-default-workspace.md) for the provider-specific parameters and requirements.

