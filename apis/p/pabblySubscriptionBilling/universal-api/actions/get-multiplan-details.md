# Pabbly Subscription Billing: Get Multiplan Details



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/get-multiplan-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/get-multiplan-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/get-multiplan-details/run', {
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
      "checkoutPage": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "multiplanList": "string",
      "pageTitle": "string",
      "plans": [
        {}
      ],
      "productId": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkoutPage` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `multiplanList` | string |  |
| `pageTitle` | string |  |
| `plans` | array<object> |  |
| `productId` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `GET /v1/multiplans/:multiplanId` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-multiplan-details.md) for the provider-specific parameters and requirements.

