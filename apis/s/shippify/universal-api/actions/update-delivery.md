# Shippify: Update Delivery

Updates delivery details in Shippify by ID or reference.

```
POST https://connect.mindcloud.co/v2/universal/apps/shippify/actions/update-delivery/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shippify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/update-delivery/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deliveryIds[]": [
      "string"
    ],
    "deliveryChanges": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shippify/actions/update-delivery/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deliveryIds[]": ["string"],
      "deliveryChanges": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deliveryIds[]` | array<string> | yes | Required array of up to 10 Shippify delivery identifiers to update. |
| `referenceIds[]` | array<string> | no | Optional array of delivery reference identifiers to update instead of delivery IDs. |
| `deliveryChanges` | object | yes | Required object describing the delivery fields to update, such as dropoff, packages, tags, cod, or referenceId. |
| `recalculatePrice` | boolean | no | Whether Shippify should recalculate the delivery price after the update. |
| `reorderRoute` | boolean | no | Whether Shippify should reorder the route after the update when the delivery belongs to a route. |
| `recalculateCity` | boolean | no | Whether Shippify should recalculate the city after the update. |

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
      "deliveriesCreated": [
        [
          {}
        ]
      ],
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
| `deliveriesCreated[]` | array<object> | Additional deliveries created by the update workflow when applicable. |
| `message` | string | Shippify result message. |

## Native endpoint

Through the native Shippify API, this operation is `PATCH /v1/deliveries/dropoff` (base URL `https://api.shippify.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-delivery.md) for the provider-specific parameters and requirements.

