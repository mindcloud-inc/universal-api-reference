# Track-POD: Add Existing Order To Route

Updates a Track-POD route by adding an existing order.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackPOD/actions/add-existing-order-to-route/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Track-POD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackPOD/actions/add-existing-order-to-route/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "route-1001",
    "orderId": "31cc9a7a-5658-4f7a-8c7c-99fe7f7173d6"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackPOD/actions/add-existing-order-to-route/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "route-1001",
      "orderId": "31cc9a7a-5658-4f7a-8c7c-99fe7f7173d6"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `allowReschedule` | boolean | no | Allow rescheduling and transferring an order with failed delivery status from another route. Default: `false`. |
| `allowTransfer` | boolean | no | Allow transferring an order without delivery status from another route. Default: `false`. |
| `id` | string | yes | Track-POD unique identifier for the route. Example: `route-1001`. |
| `orderId` | string | yes | Track-POD unique identifier for the order. Example: `31cc9a7a-5658-4f7a-8c7c-99fe7f7173d6`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Detail": "string",
      "Status": 1,
      "Title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Detail` | string | A human-readable explanation specific to this response. |
| `Status` | number | The HTTP status code for the response |
| `Title` | string | A short, human-readable summary of the response |

## Native endpoint

Through the native Track-POD API, this operation is `PUT /Route/Id/:id/Order/Id/:orderId` (base URL `https://api.track-pod.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-existing-order-to-route.md) for the provider-specific parameters and requirements.

