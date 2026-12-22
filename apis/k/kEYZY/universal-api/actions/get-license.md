# KEYZY: Get License

Retrieves details for a specific KEYZY license.

```
POST https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/get-license/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KEYZY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/get-license/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "serial": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/get-license/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "serial": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `serial` | string | yes | A license serial number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "createdAt": "string",
        "dealerId": 1,
        "dealerName": "Ava Chen",
        "definer": "string",
        "email": "ava@example.com",
        "endAt": 1,
        "id": 1,
        "imageUrl": "https://example.com",
        "name": "Ava Chen",
        "registered": true,
        "serial": "string",
        "skuId": 1,
        "skuName": "Ava Chen",
        "skuNumber": "string",
        "skuUpgrade": "string",
        "skuUrl": "https://example.com",
        "startAt": 1,
        "type": "string",
        "updatedAt": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.createdAt` | string | Creation timestamp. |
| `data.dealerId` | number | Dealer ID. |
| `data.dealerName` | string | Dealer name. |
| `data.definer` | string | License definer. |
| `data.email` | string | Licensee email. |
| `data.endAt` | number | License end timestamp. |
| `data.id` | number | License record ID. |
| `data.imageUrl` | string | License image URL. |
| `data.name` | string | Licensee name. |
| `data.registered` | boolean | Whether the license is registered. |
| `data.serial` | string | License serial number. |
| `data.skuId` | number | SKU ID. |
| `data.skuName` | string | SKU name. |
| `data.skuNumber` | string | SKU number. |
| `data.skuUpgrade` | string | Upgrade SKU reference. |
| `data.skuUrl` | string | SKU URL. |
| `data.startAt` | number | License start timestamp. |
| `data.type` | string | License type. |
| `data.updatedAt` | string | Last update timestamp. |

## Native endpoint

Through the native KEYZY API, this operation is `GET /licenses/show-license/:serial` (base URL `https://api.keyzy.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-license.md) for the provider-specific parameters and requirements.

