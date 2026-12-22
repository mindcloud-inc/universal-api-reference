# Extensiv 3PL Warehouse: Get User

Retrieves a user's information.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | Extensiv User ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "description": "string",
      "itemId": 1,
      "sku": "string",
      "upc": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the item is active. |
| `description` | string | Item description. |
| `itemId` | number | Extensiv item identifier. |
| `sku` | string | Item SKU. |
| `upc` | string | Item UPC. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `GET /uiproperties/users/:userId` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

