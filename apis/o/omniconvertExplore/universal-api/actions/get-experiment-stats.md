# Omniconvert Explore: Get Experiment Stats

Retrieves experiment statistics from Omniconvert Explore.

```
POST https://connect.mindcloud.co/v2/universal/apps/omniconvertExplore/actions/get-experiment-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Omniconvert Explore `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/omniconvertExplore/actions/get-experiment-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "experimentId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/omniconvertExplore/actions/get-experiment-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "experimentId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `experimentId` | number | yes | Identifier of the experiment taken from the experiments list. |
| `filter` | string | no | Experiment stats filter carrier documented by Omniconvert (interval-start, interval-end). |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Omniconvert Explore API returns.

## Native endpoint

Through the native Omniconvert Explore API, this operation is `GET /experiments/:experimentId/stats` (base URL `https://api.omniconvert.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-experiment-stats.md) for the provider-specific parameters and requirements.

