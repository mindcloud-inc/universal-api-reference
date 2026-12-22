# Datastreamer: Create Data365 X Keywords Job

Creates a Data365 X keyword search job in Datastreamer.

```
POST https://connect.mindcloud.co/v2/universal/apps/datastreamer/actions/create-data365-x-keywords-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datastreamer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datastreamer/actions/create-data365-x-keywords-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datastreamer/actions/create-data365-x-keywords-job/run', {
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
| `componentId` | string | no |  |
| `data_source` | string | no |  |
| `from` | string | no |  |
| `job_name` | string | no |  |
| `job_type` | string | no |  |
| `pipelineId` | string | no |  |
| `query` | object | no |  |
| `ready` | string | no |  |
| `to` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Datastreamer API returns.

## Native endpoint

Through the native Datastreamer API, this operation is `POST /api/pipelines/:pipelineId/components/:componentId/jobs` (base URL `https://api.platform.datastreamer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-data365-x-keywords-job.md) for the provider-specific parameters and requirements.

