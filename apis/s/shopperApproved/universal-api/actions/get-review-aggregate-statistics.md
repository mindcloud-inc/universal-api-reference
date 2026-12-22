# Shopper Approved: Get Review Aggregate Statistics

Retrieves review aggregate statistics from Shopper Approved.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopperApproved/actions/get-review-aggregate-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopper Approved `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopperApproved/actions/get-review-aggregate-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopperApproved/actions/get-review-aggregate-statistics/run', {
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
      "1Star": 1,
      "2Star": 1,
      "3Star": 1,
      "4Star": 1,
      "5Star": 1,
      "averageRating": 1,
      "otherQuestions": {},
      "siteId": "string",
      "siteLabel": "string",
      "siteUrl": "https://example.com",
      "totalReviews": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `1Star` | number |  |
| `2Star` | number |  |
| `3Star` | number |  |
| `4Star` | number |  |
| `5Star` | number |  |
| `averageRating` | number |  |
| `otherQuestions` | object |  |
| `siteId` | string |  |
| `siteLabel` | string |  |
| `siteUrl` | string |  |
| `totalReviews` | number |  |

## Native endpoint

Through the native Shopper Approved API, this operation is `GET /aggregates/reviews/:siteid` (base URL `https://api.shopperapproved.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-review-aggregate-statistics.md) for the provider-specific parameters and requirements.

