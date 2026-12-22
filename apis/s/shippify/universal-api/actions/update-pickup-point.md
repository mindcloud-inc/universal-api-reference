# Shippify: Update Pickup Point

Updates pickup details for deliveries in Shippify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shippify/actions/update-pickup-point/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shippify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/update-pickup-point/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deliveryIds": "string",
    "deliveryChanges": {},
    "recalculatePrice": true,
    "reorderRoute": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shippify/actions/update-pickup-point/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deliveryIds": "string",
      "deliveryChanges": {},
      "recalculatePrice": true,
      "reorderRoute": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deliveryIds` | string | yes | Comma-separated Shippify delivery identifiers to update, up to 10 per request. |
| `deliveryChanges` | object | yes | Required object describing pickup contact and or pickup location changes. |
| `recalculatePrice` | boolean | yes | Whether Shippify should recalculate the delivery price after the update. |
| `reorderRoute` | boolean | yes | Whether Shippify should reorder the route after the update when the delivery belongs to a route. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "data": {
        "jobs": "string"
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Shippify result code. |
| `data.jobs` | string | Additional job identifier when Shippify creates a background process. |
| `message` | string | Shippify result message. |

## Native endpoint

Through the native Shippify API, this operation is `PATCH /v1/deliveries/pickup` (base URL `https://api.shippify.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-pickup-point.md) for the provider-specific parameters and requirements.

