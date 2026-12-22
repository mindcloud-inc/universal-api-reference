# Census Bureau: Query 2023 Community Resilience Estimates Puerto Rico

Queries Census Bureau 2023 Puerto Rico community resilience estimates.

```
POST https://connect.mindcloud.co/v2/universal/apps/censusBureau/actions/query2023-community-resilience-estimates-puerto-rico/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Census Bureau `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/censusBureau/actions/query2023-community-resilience-estimates-puerto-rico/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/censusBureau/actions/query2023-community-resilience-estimates-puerto-rico/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Census Bureau API returns.

## Native endpoint

Through the native Census Bureau API, this operation is `GET /2023/crepuertorico` (base URL `https://api.census.gov/data`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query2023-community-resilience-estimates-puerto-rico.md) for the provider-specific parameters and requirements.

