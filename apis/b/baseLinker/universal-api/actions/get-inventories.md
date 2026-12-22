# BaseLinker: Get Inventories

Retrieves inventories from BaseLinker.

```
POST https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/get-inventories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BaseLinker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/get-inventories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/baseLinker/actions/get-inventories/run', {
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
      "inventories": [
        {
          "defaultLanguage": "string",
          "defaultPriceGroup": 1,
          "defaultWarehouse": "string",
          "description": "string",
          "inventoryId": 1,
          "isDefault": true,
          "languages": [
            "string"
          ],
          "name": "Ava Chen",
          "priceGroups": [
            1
          ],
          "reservations": true,
          "warehouses": [
            "string"
          ]
        }
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `inventories[].defaultLanguage` | string |  |
| `inventories[].defaultPriceGroup` | number |  |
| `inventories[].defaultWarehouse` | string |  |
| `inventories[].description` | string |  |
| `inventories[].inventoryId` | number |  |
| `inventories[].isDefault` | boolean |  |
| `inventories[].languages[]` | string |  |
| `inventories[].name` | string |  |
| `inventories[].priceGroups[]` | number |  |
| `inventories[].reservations` | boolean |  |
| `inventories[].warehouses[]` | string |  |
| `status` | string |  |

## Native endpoint

Through the native BaseLinker API, this operation is `POST /connector.php` (base URL `https://api.baselinker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inventories.md) for the provider-specific parameters and requirements.

