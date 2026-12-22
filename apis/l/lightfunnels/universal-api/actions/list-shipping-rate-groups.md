# Lightfunnels: List Shipping Rate Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/list-shipping-rate-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightfunnels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/list-shipping-rate-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/list-shipping-rate-groups/run', {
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
      "shippingRateGroups": {
        "createdAt": "string",
        "id": "string",
        "rates": [
          {}
        ],
        "title": "string",
        "updatedAt": "string",
        "zones": [
          {}
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `shippingRateGroups` | array<object> |  |
| `shippingRateGroups.createdAt` | string |  |
| `shippingRateGroups.id` | string |  |
| `shippingRateGroups.rates` | array<object> |  |
| `shippingRateGroups.title` | string |  |
| `shippingRateGroups.updatedAt` | string |  |
| `shippingRateGroups.zones` | array<object> |  |

## Native endpoint

Through the native Lightfunnels API, this operation is `POST /api/v2` (base URL `https://services.lightfunnels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-shipping-rate-groups.md) for the provider-specific parameters and requirements.

