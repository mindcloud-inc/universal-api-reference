# Extensiv 3PL Warehouse: Activate Item

Activates an item in Extensiv 3PL Warehouse.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/activate-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/activate-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1,
    "itemId": 1,
    "activate": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/activate-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1,
      "itemId": 1,
      "activate": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | Extensiv customer identifier. |
| `itemId` | number | yes | Extensiv item identifier. |
| `activate` | boolean | yes | Whether to activate or deactivate the item. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "itemId": 1,
      "message": "string",
      "sku": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the item is active. |
| `itemId` | number | Activated or deactivated item identifier. |
| `message` | string | Provider status message. |
| `sku` | string | Item SKU. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `PUT /customers/{customer_id}/items/{item_id}/activator` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/activate-item.md) for the provider-specific parameters and requirements.

