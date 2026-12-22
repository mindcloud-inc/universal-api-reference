# Frontegg: List Roles

Finds roles in your Frontegg environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/list-roles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frontegg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/list-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/list-roles/run', {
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
      "createdAt": "string",
      "description": "string",
      "firstUserRole": true,
      "id": "string",
      "isDefault": true,
      "key": "string",
      "level": 1,
      "name": "Ava Chen",
      "tenantId": {},
      "updatedAt": "string",
      "vendorId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `description` | string |  |
| `firstUserRole` | boolean |  |
| `id` | string |  |
| `isDefault` | boolean |  |
| `key` | string |  |
| `level` | number |  |
| `name` | string |  |
| `tenantId` | object |  |
| `updatedAt` | string |  |
| `vendorId` | string |  |

## Native endpoint

Through the native Frontegg API, this operation is `GET /identity/resources/roles/v1` (base URL `https://api.frontegg.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-roles.md) for the provider-specific parameters and requirements.

