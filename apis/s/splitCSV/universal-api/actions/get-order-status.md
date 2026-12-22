# Split CSV: Get Order Status

Retrieves the status of an order in Split CSV.

```
POST https://connect.mindcloud.co/v2/universal/apps/splitCSV/actions/get-order-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Split CSV `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/splitCSV/actions/get-order-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "latest"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/splitCSV/actions/get-order-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "latest"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The order ID returned by Create Order. Use latest to retrieve the most recent order. Example: `latest`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "status": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | A download URL for the completed split archive when available. |
| `created` | date | The order creation timestamp in ISO8601 format. |
| `id` | string | The order id. |
| `name` | string | The order name, typically driven by the source file name. |
| `status` | string | The current order status. |
| `updated` | date | The most recent order update timestamp in ISO8601 format. |

## Native endpoint

Through the native Split CSV API, this operation is `GET /app/api/v1/orders/:id/status` (base URL `https://www.splitcsv.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-status.md) for the provider-specific parameters and requirements.

