# Rebrandly: Get Link OpenGraph

Retrieves OpenGraph metadata for a link in Rebrandly.

```
POST https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/get-link-open-graph/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rebrandly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/get-link-open-graph/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "be1dc193df104ee9b9878f528a933490"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/get-link-open-graph/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "be1dc193df104ee9b9878f528a933490"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier of the branded short link. Example: `be1dc193df104ee9b9878f528a933490`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rebrandly API returns.

## Native endpoint

Through the native Rebrandly API, this operation is `GET /links/:id/opengraph` (base URL `https://api.rebrandly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-link-open-graph.md) for the provider-specific parameters and requirements.

