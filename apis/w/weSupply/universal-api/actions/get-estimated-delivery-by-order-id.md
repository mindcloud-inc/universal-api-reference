# WeSupply: Get Estimated Delivery By Order ID

Retrieves estimated delivery details from WeSupply by order ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-estimated-delivery-by-order-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeSupply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-estimated-delivery-by-order-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderExternalOrderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-estimated-delivery-by-order-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderExternalOrderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderExternalOrderId` | string | yes | The external order identifier used in WeSupply to look up the delivery estimate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "EstimateUTCOffset": 1,
      "EstimateUTCTimestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `EstimateUTCOffset` | number | UTC offset in seconds for the delivery estimate window. |
| `EstimateUTCTimestamp` | string | Estimated delivery timestamp or timestamp range returned by WeSupply. |

## Native endpoint

Through the native WeSupply API, this operation is `POST /getEstimatedDeliveryByOrderId` (base URL `https://{{credentials.subdomain}}.labs.wesupply.xyz/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-estimated-delivery-by-order-id.md) for the provider-specific parameters and requirements.

