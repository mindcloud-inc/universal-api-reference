# Pabbly Subscription Billing: Create Monthly Recurring Revenue Status



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/create-monthly-recurring-revenue-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/create-monthly-recurring-revenue-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/create-monthly-recurring-revenue-status/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "emailId": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "status": "string",
      "totalAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `emailId` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `status` | string |  |
| `totalAmount` | number |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `POST /v1/mrrsubscription` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-monthly-recurring-revenue-status.md) for the provider-specific parameters and requirements.

