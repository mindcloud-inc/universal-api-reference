# Shippify: Get Route Information

Retrieves route details from Shippify by route or delivery ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-route-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shippify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-route-information/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shippify/actions/get-route-information/run', {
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
| `id` | string | yes | Route identifier to query, or a delivery ID that belongs to the route. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "route": {
        "currencyCode": "string",
        "deliveries": [
          [
            {}
          ]
        ],
        "id": "string",
        "referenceId": "string",
        "status": "string",
        "stepIds": [
          [
            {}
          ]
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
| `route.currencyCode` | string | Route currency code. |
| `route.deliveries[]` | array<object> | Deliveries currently attached to the route. |
| `route.id` | string | Route identifier. |
| `route.referenceId` | string | Route reference identifier. |
| `route.status` | string | Route status. |
| `route.stepIds[]` | array<object> | Route step identifiers. |

## Native endpoint

Through the native Shippify API, this operation is `GET /v1/routes/:id` (base URL `https://api.shippify.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-route-information.md) for the provider-specific parameters and requirements.

