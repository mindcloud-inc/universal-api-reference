# Zillow Agent Reviews Universal API Examples

These examples use the MindCloud API key and Zillow Agent Reviews connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List reviewees

Retrieves reviewees from Zillow Agent Reviews.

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

Example response:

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

See the full [List reviewees action reference](actions/list-reviewees.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zillowAgentReviews/latest/actions/list-reviewees).
