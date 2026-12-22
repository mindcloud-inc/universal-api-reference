# BoxHero: Get Item

Retrieves an item from BoxHero.

```
POST https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BoxHero `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemId` | number | yes | Unique identifier for the item |
| `locationIds[]` | array<number> | no | Use these locations for quantity calculation |

## Response

```json
{
  "success": true,
  "data": [
    {
      "item": {
        "attrs": [
          {
            "id": 1,
            "name": "Ava Chen",
            "type": "string",
            "value": "string"
          }
        ],
        "barcode": "string",
        "cost": "string",
        "id": 1,
        "name": "Ava Chen",
        "photo_url": "https://example.com",
        "price": "string",
        "quantities": [
          {
            "location_id": 1,
            "quantity": 1
          }
        ],
        "quantity": 1,
        "sku": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `item.attrs[].id` | number |  |
| `item.attrs[].name` | string |  |
| `item.attrs[].type` | string |  |
| `item.attrs[].value` | string |  |
| `item.barcode` | string |  |
| `item.cost` | string |  |
| `item.id` | number |  |
| `item.name` | string |  |
| `item.photo_url` | string |  |
| `item.price` | string |  |
| `item.quantities[].location_id` | number |  |
| `item.quantities[].quantity` | number |  |
| `item.quantity` | number |  |
| `item.sku` | string |  |

## Native endpoint

Through the native BoxHero API, this operation is `GET /v1/items/:item_id` (base URL `https://rest.boxhero-app.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item.md) for the provider-specific parameters and requirements.

