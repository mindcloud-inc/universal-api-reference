# GrowthBook: Postcopytransform

Copies a transform in your GrowthBook organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/post-copy-transform/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrowthBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/post-copy-transform/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "visualChangesetId": "sample_id_1",
    "copy": "sample",
    "mode": "sample"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/post-copy-transform/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "visualChangesetId": "sample_id_1",
      "copy": "sample",
      "mode": "sample"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `visualChangesetId` | string | yes | Default: `sample_id_1`. |
| `copy` | string | yes | Default: `sample`. |
| `mode` | string | yes | Default: `sample`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GrowthBook API returns.

## Native endpoint

Through the native GrowthBook API, this operation is `POST /transform-copy` (base URL `https://api.growthbook.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/post-copy-transform.md) for the provider-specific parameters and requirements.

