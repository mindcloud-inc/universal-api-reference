# Omniconvert Explore: Get Website Stats

Retrieves website statistics from Omniconvert Explore.

```
POST https://connect.mindcloud.co/v2/universal/apps/omniconvertExplore/actions/get-website-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Omniconvert Explore `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/omniconvertExplore/actions/get-website-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/omniconvertExplore/actions/get-website-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `intervalEnd` | string | no | End date filter for the stats interval. |
| `intervalStart` | string | no | Start date filter for the stats interval. |
| `type` | string | no | Stats type selector documented by Omniconvert. |
| `websiteId` | number | yes | Website identifier used in the endpoint path. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Omniconvert Explore API returns.

## Native endpoint

Through the native Omniconvert Explore API, this operation is `GET /websites/:websiteId/stats` (base URL `https://api.omniconvert.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-website-stats.md) for the provider-specific parameters and requirements.

