# Mekari Qontak: List Products

Retrieves products from Mekari Qontak.

```
POST https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/get-all-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mekari Qontak `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/get-all-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/get-all-products/run', {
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
      "currentPage": 1,
      "meta": {
        "developerMessage": "string",
        "errorCode": "string",
        "info": "string",
        "message": "string",
        "status": 1,
        "type": "string"
      },
      "response": [
        {}
      ],
      "totalCurrentData": 1,
      "totalData": 1,
      "totalPage": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPage` | number |  |
| `meta` | object |  |
| `meta.developerMessage` | string |  |
| `meta.errorCode` | string |  |
| `meta.info` | string |  |
| `meta.message` | string |  |
| `meta.status` | number |  |
| `meta.type` | string |  |
| `response` | array<object> |  |
| `totalCurrentData` | number |  |
| `totalData` | number |  |
| `totalPage` | number |  |

## Native endpoint

Through the native Mekari Qontak API, this operation is `GET qontak/crm/products` (base URL `https://api.mekari.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-products.md) for the provider-specific parameters and requirements.

