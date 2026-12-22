# Zillow Agent Reviews: List reviewees

Retrieves reviewees from Zillow Agent Reviews.

```
POST https://connect.mindcloud.co/v2/universal/apps/zillowAgentReviews/actions/list-reviewees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zillow Agent Reviews `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowAgentReviews/actions/list-reviewees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zillowAgentReviews/actions/list-reviewees/run', {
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
      "AccountIdReviewee": "string",
      "AverageReviewRating": 1,
      "BridgeModificationTimestamp": "2026-05-07T12:00:00.000Z",
      "ReviewCount": 1,
      "RevieweeBusinessName": "Ava Chen",
      "RevieweeEmail": "ava@example.com",
      "RevieweeFullName": "Ava Chen",
      "RevieweeKey": "string",
      "RevieweeProfileURL": "https://example.com",
      "RevieweeScreenName": "Ava Chen",
      "RevieweeTitle": "string",
      "ReviewRequestURL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AccountIdReviewee` | string | Primary identifier for reviewees. |
| `AverageReviewRating` | number | Reviewee's average rating. |
| `BridgeModificationTimestamp` | date | Timestamp for the latest Bridge-side modification. |
| `ReviewCount` | number | Number of reviews for the reviewee. |
| `RevieweeBusinessName` | string | Reviewee business name. |
| `RevieweeEmail` | string | Reviewee email. |
| `RevieweeFullName` | string | Reviewee full name. |
| `RevieweeKey` | string | Bridge primary key for reviewees. |
| `RevieweeProfileURL` | string | Reviewee profile URL. |
| `RevieweeScreenName` | string | Reviewee screen name. |
| `RevieweeTitle` | string | Reviewee title. |
| `ReviewRequestURL` | string | Review request URL. |

## Native endpoint

Through the native Zillow Agent Reviews API, this operation is `GET /OData/reviews/Reviewees` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reviewees.md) for the provider-specific parameters and requirements.

