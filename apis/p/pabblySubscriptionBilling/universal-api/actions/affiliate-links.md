# Pabbly Subscription Billing: Affiliate Links



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/affiliate-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/affiliate-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/affiliate-links/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "affiliateUrl": "https://example.com",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "targetUrl": "https://example.com",
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliateUrl` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `targetUrl` | string |  |
| `title` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `GET /v1/affiliate/links` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/affiliate-links.md) for the provider-specific parameters and requirements.

