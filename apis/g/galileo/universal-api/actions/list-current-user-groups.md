# Galileo: List Current User Groups

Retrieves groups for the current Galileo user.

```
POST https://connect.mindcloud.co/v2/universal/apps/galileo/actions/list-current-user-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Galileo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/galileo/actions/list-current-user-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/galileo/actions/list-current-user-groups/run', {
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
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "permissions": [
        {
          "action": "string",
          "allowed": true,
          "message": "string"
        }
      ],
      "role": "string",
      "size": 1,
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `permissions` | array<object> |  |
| `permissions[].action` | string |  |
| `permissions[].allowed` | boolean |  |
| `permissions[].message` | string |  |
| `role` | string |  |
| `size` | number |  |
| `visibility` | string |  |

## Native endpoint

Through the native Galileo API, this operation is `GET /v2/current_user/groups` (base URL `https://api.galileo.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-current-user-groups.md) for the provider-specific parameters and requirements.

