# Shippify: Get Delivery Information

Retrieves delivery details from Shippify by ID or reference.

```
POST https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-delivery-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shippify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-delivery-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-delivery-information/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Shippify delivery identifier or reference ID to query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_status": "string",
      "company": "string",
      "distance": 1,
      "dropoff": {
        "date": "string"
      },
      "id": "string",
      "items": [
        [
          {}
        ]
      ],
      "pickup": {
        "date": "string"
      },
      "recipient": {
        "email": "ava@example.com",
        "name": "Ava Chen"
      },
      "referenceId": "string",
      "status": 1,
      "tags": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_status` | string | Delivery status label. |
| `company` | string | Owning company name. |
| `distance` | number | Delivery distance. |
| `dropoff.date` | string | Dropoff datetime. |
| `id` | string | Delivery identifier. |
| `items[]` | array<object> | Delivery item rows. |
| `pickup.date` | string | Pickup datetime. |
| `recipient.email` | string | Recipient email. |
| `recipient.name` | string | Recipient name. |
| `referenceId` | string | Delivery reference identifier. |
| `status` | number | Delivery status code. |
| `tags[]` | array<object> | Delivery tag rows. |

## Native endpoint

Through the native Shippify API, this operation is `GET /v1/deliveries/:id/complete` (base URL `https://api.shippify.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-delivery-information.md) for the provider-specific parameters and requirements.

