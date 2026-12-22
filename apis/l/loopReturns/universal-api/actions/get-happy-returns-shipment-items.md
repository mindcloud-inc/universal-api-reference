# Loop Returns: Get Happy Returns Shipment Items



```
POST https://connect.mindcloud.co/v2/universal/apps/loopReturns/actions/get-happy-returns-shipment-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loop Returns `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopReturns/actions/get-happy-returns-shipment-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shipmentId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopReturns/actions/get-happy-returns-shipment-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shipmentId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Example: `1`. |
| `shipmentId` | number | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Loop Returns API returns.

## Native endpoint

Through the native Loop Returns API, this operation is `GET /happy-returns/shipments/:shipmentId/items` (base URL `https://api.loopreturns.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-happy-returns-shipment-items.md) for the provider-specific parameters and requirements.

