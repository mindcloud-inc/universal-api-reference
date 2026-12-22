# Printful: Estimate Order Costs

Estimates costs for a Printful order draft.

```
POST https://connect.mindcloud.co/v2/universal/apps/printful/actions/estimate-order-costs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Printful `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printful/actions/estimate-order-costs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printful/actions/estimate-order-costs/run', {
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
      "costs": {},
      "retail_costs": {},
      "shipments": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `costs` | object |  |
| `retail_costs` | object |  |
| `shipments` | array<object> |  |

## Native endpoint

Through the native Printful API, this operation is `POST /orders/estimate-costs` (base URL `https://api.printful.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/estimate-order-costs.md) for the provider-specific parameters and requirements.

