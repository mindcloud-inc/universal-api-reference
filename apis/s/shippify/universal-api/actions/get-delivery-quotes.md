# Shippify: Get Delivery Quotes

Retrieves delivery quotes from Shippify for up to 100 deliveries.

```
POST https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-delivery-quotes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shippify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-delivery-quotes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deliveries[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-delivery-quotes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deliveries[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | no | Optional Shippify company identifier where the deliveries would be created. |
| `type` | string | no | Optional Shippify delivery type such as slot, express, or flex. |
| `deliveries[]` | array<object> | yes | Required array of Shippify delivery payload objects using the documented pickup, dropoff, packages, referenceId, tags, extraData, and cod structure. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deliveries": [
        [
          {}
        ]
      ],
      "name": "Ava Chen",
      "quoteId": 1,
      "timeWindows": [
        [
          {}
        ]
      ],
      "totalPrice": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deliveries[]` | array<object> | Per-delivery quote breakdown. |
| `name` | string | Quote name. |
| `quoteId` | number | Quote identifier returned by Shippify. |
| `timeWindows[]` | array<object> | Available time windows for the quoted delivery option. |
| `totalPrice` | number | Total quoted price. |

## Native endpoint

Through the native Shippify API, this operation is `POST /v2/pricing/quotes/available` (base URL `https://api.shippify.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-delivery-quotes.md) for the provider-specific parameters and requirements.

