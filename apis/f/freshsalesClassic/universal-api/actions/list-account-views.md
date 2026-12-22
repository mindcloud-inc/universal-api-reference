# Freshsales Classic: List Account Views

Retrieves account views from Freshsales Classic.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-account-views/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshsales Classic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-account-views/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-account-views/run', {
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
      "currentUserPermissions": [
        "string"
      ],
      "id": 1,
      "isDefault": true,
      "modelClassName": "Ava Chen",
      "name": "Ava Chen",
      "updatedAt": "string",
      "userId": 1,
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentUserPermissions` | array<string> |  |
| `id` | number |  |
| `isDefault` | boolean |  |
| `modelClassName` | string |  |
| `name` | string |  |
| `updatedAt` | string |  |
| `userId` | number |  |
| `userName` | string |  |

## Native endpoint

Through the native Freshsales Classic API, this operation is `GET /sales_accounts/filters` (base URL `https://{{credentials.bundleAlias}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-account-views.md) for the provider-specific parameters and requirements.

