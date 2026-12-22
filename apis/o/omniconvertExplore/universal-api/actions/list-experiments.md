# Omniconvert Explore: List Experiments

Retrieves experiments for a website from Omniconvert Explore.

```
POST https://connect.mindcloud.co/v2/universal/apps/omniconvertExplore/actions/list-experiments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Omniconvert Explore `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/omniconvertExplore/actions/list-experiments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/omniconvertExplore/actions/list-experiments/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Experiment list filter carrier documented by Omniconvert (experiment-type, website-id, experiment-tag). |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Omniconvert Explore API returns.

## Native endpoint

Through the native Omniconvert Explore API, this operation is `GET /experiments` (base URL `https://api.omniconvert.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-experiments.md) for the provider-specific parameters and requirements.

