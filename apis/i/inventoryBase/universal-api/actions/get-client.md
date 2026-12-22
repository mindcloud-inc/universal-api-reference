# InventoryBase: Get Client

Retrieves a client from InventoryBase by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/inventoryBase/actions/get-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InventoryBase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inventoryBase/actions/get-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inventoryBase/actions/get-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | number | yes | The InventoryBase client ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "city": "string",
        "line1": "string",
        "postcode": "string"
      },
      "company": "string",
      "createdAt": "string",
      "customFields": {},
      "disabledTypes": [
        "string"
      ],
      "email": "ava@example.com",
      "emailNotifications": true,
      "id": 1,
      "isAdminManager": true,
      "isManager": true,
      "isTypist": true,
      "loginEnabled": true,
      "name": "Ava Chen",
      "role": 1,
      "settings": {},
      "telephone": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `address.city` | string |  |
| `address.line1` | string |  |
| `address.postcode` | string |  |
| `company` | string |  |
| `createdAt` | string |  |
| `customFields` | object |  |
| `disabledTypes` | array<string> |  |
| `email` | string |  |
| `emailNotifications` | boolean |  |
| `id` | number |  |
| `isAdminManager` | boolean |  |
| `isManager` | boolean |  |
| `isTypist` | boolean |  |
| `loginEnabled` | boolean |  |
| `name` | string |  |
| `role` | number |  |
| `settings` | object |  |
| `telephone` | string |  |
| `website` | string |  |

## Native endpoint

Through the native InventoryBase API, this operation is `GET /clients/:clientId` (base URL `https://api.inventorybase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client.md) for the provider-specific parameters and requirements.

