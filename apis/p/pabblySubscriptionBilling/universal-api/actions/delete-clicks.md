# Pabbly Subscription Billing: Delete Clicks



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/delete-clicks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/delete-clicks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/delete-clicks/run', {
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
      "affiliateEmail": "ava@example.com",
      "affiliateId": "string",
      "commissionId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "ipAddress": "string",
      "linkId": "https://example.com",
      "linkTitle": "https://example.com",
      "referralUrl": "https://example.com",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliateEmail` | string |  |
| `affiliateId` | string |  |
| `commissionId` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `ipAddress` | string |  |
| `linkId` | string |  |
| `linkTitle` | string |  |
| `referralUrl` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `DELETE /v1/commissions/clicks/:clickId` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-clicks.md) for the provider-specific parameters and requirements.

