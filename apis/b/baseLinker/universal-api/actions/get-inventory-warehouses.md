# BaseLinker: Get Inventory Warehouses

Retrieves inventory warehouses from BaseLinker.

```
POST https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/get-inventory-warehouses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BaseLinker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/get-inventory-warehouses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inventory_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/get-inventory-warehouses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inventory_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inventory_id` | number | yes | Inventory identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string",
      "warehouses": [
        {
          "description": {},
          "isDefault": true,
          "name": "Ava Chen",
          "stockEdition": true,
          "warehouseId": 1,
          "warehouseType": "string"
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
| `status` | string |  |
| `warehouses[].description` | object |  |
| `warehouses[].isDefault` | boolean |  |
| `warehouses[].name` | string |  |
| `warehouses[].stockEdition` | boolean |  |
| `warehouses[].warehouseId` | number |  |
| `warehouses[].warehouseType` | string |  |

## Native endpoint

Through the native BaseLinker API, this operation is `POST /connector.php` (base URL `https://api.baselinker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inventory-warehouses.md) for the provider-specific parameters and requirements.

