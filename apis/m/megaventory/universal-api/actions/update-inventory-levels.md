# Megaventory: Update Inventory Levels

Updates inventory levels in Megaventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/update-inventory-levels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Megaventory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/update-inventory-levels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mvProductStockUpdateList": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/update-inventory-levels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mvProductStockUpdateList": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mvProductStockUpdateList` | list<object> | yes | JSON array of inventory level update objects. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mvProductStockUpdateList": [
        {}
      ],
      "ResponseStatus": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mvProductStockUpdateList` | array<object> |  |
| `ResponseStatus` | object |  |

## Native endpoint

Through the native Megaventory API, this operation is `POST /json/reply/InventoryLocationStockProductStockUpdate` (base URL `https://api.megaventory.com/v2017a`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-inventory-levels.md) for the provider-specific parameters and requirements.

