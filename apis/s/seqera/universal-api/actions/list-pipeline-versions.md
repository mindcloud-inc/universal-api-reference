# Seqera: List Pipeline Versions

Retrieves pipeline versions from Seqera.

```
POST https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-pipeline-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seqera `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-pipeline-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pipelineId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-pipeline-versions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pipelineId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isPublished` | boolean | no |  |
| `max` | number | no |  |
| `offset` | number | no |  |
| `pipelineId` | number | yes |  |
| `search` | string | no |  |
| `workspaceId` | number | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Seqera API returns.

## Native endpoint

Through the native Seqera API, this operation is `GET /pipelines/:pipelineId/versions` (base URL `https://api.cloud.seqera.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pipeline-versions.md) for the provider-specific parameters and requirements.

