# Gumroad: List Subscribers

Retrieves subscribers for a Gumroad product.

```
POST https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/list-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gumroad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/list-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | The product ID. |
| `email` | string | no | Filter subscribers by this email. |
| `paginated` | boolean | no | Set to true to limit the response and return a next page key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextPageKey": "string",
      "nextPageUrl": "https://example.com",
      "subscribers": [
        [
          {}
        ]
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextPageKey` | string |  |
| `nextPageUrl` | string |  |
| `subscribers[]` | array<object> |  |
| `subscribers[].cancelledAt` | date |  |
| `subscribers[].chargeOccurrenceCount` | number |  |
| `subscribers[].createdAt` | date |  |
| `subscribers[].endedAt` | date |  |
| `subscribers[].failedAt` | date |  |
| `subscribers[].freeTrialEndsAt` | date |  |
| `subscribers[].id` | string |  |
| `subscribers[].licenseKey` | string |  |
| `subscribers[].productId` | string |  |
| `subscribers[].productName` | string |  |
| `subscribers[].purchaseIds[]` | array<string> |  |
| `subscribers[].recurrence` | string |  |
| `subscribers[].status` | string |  |
| `subscribers[].userEmail` | string |  |
| `subscribers[].userId` | string |  |
| `subscribers[].userRequestedCancellationAt` | date |  |
| `success` | boolean |  |

## Native endpoint

Through the native Gumroad API, this operation is `GET /products/:product_id/subscribers` (base URL `https://api.gumroad.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscribers.md) for the provider-specific parameters and requirements.

