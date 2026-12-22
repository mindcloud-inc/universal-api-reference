# Emporix Commerce Engine: List Site Availability

Retrieves site availability from Emporix Commerce Engine.

```
POST https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/list-site-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emporix Commerce Engine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/list-site-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "site": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/list-site-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "site": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `site` | string | yes | The Emporix site code to retrieve availability for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": true,
      "distributionChannel": "string",
      "id": "string",
      "metadata": {},
      "popularity": 1,
      "productId": "string",
      "site": "string",
      "stockLevel": 1,
      "vendorId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | boolean |  |
| `distributionChannel` | string |  |
| `id` | string |  |
| `metadata` | object |  |
| `popularity` | number |  |
| `productId` | string |  |
| `site` | string |  |
| `stockLevel` | number |  |
| `vendorId` | string |  |

## Native endpoint

Through the native Emporix Commerce Engine API, this operation is `GET /availability/{{credentials.tenantId}}/availability/site/:site` (base URL `https://api.emporix.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-site-availability.md) for the provider-specific parameters and requirements.

