# City of Tampa, Florida: List Job Openings

Retrieves job openings from City of Tampa, Florida.

```
POST https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-job-openings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a City of Tampa, Florida `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-job-openings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-job-openings/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native City of Tampa, Florida API returns.

## Native endpoint

Through the native City of Tampa, Florida API, this operation is `GET https://jobapscloud.com/Tampa/rss.asp` (base URL `https://www.tampa.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-job-openings.md) for the provider-specific parameters and requirements.

