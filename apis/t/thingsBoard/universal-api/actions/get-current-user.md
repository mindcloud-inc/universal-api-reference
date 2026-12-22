# ThingsBoard: Get Current User

Retrieves the current user from ThingsBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThingsBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-current-user/run', {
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
      "authority": "string",
      "createdTime": 1,
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": {
        "entityType": "string",
        "id": "string"
      },
      "lastName": "Chen",
      "name": "Ava Chen",
      "phone": "string",
      "tenantId": {
        "entityType": "string",
        "id": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authority` | string |  |
| `createdTime` | number |  |
| `email` | string |  |
| `firstName` | string |  |
| `id.entityType` | string |  |
| `id.id` | string |  |
| `lastName` | string |  |
| `name` | string |  |
| `phone` | string |  |
| `tenantId.entityType` | string |  |
| `tenantId.id` | string |  |

## Native endpoint

Through the native ThingsBoard API, this operation is `GET /auth/user` (base URL `{{credentials.baseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

