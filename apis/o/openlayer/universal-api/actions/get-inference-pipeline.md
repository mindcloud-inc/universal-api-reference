# Openlayer: Get Inference Pipeline

Retrieves an inference pipeline from Openlayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-inference-pipeline/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Openlayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-inference-pipeline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inferencePipelineId": "442e5769-8b85-4761-a3d5-6a7d6c080159"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-inference-pipeline/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inferencePipelineId": "442e5769-8b85-4761-a3d5-6a7d6c080159"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inferencePipelineId` | string | yes | Openlayer inference pipeline ID. Default: `442e5769-8b85-4761-a3d5-6a7d6c080159`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateCreated": "string",
      "dateUpdated": "string",
      "description": "string",
      "id": "string",
      "links": {
        "app": "https://example.com"
      },
      "name": "Ava Chen",
      "paused": true,
      "projectId": "string",
      "status": "string",
      "storageType": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateCreated` | string |  |
| `dateUpdated` | string |  |
| `description` | string |  |
| `id` | string |  |
| `links.app` | string |  |
| `name` | string |  |
| `paused` | boolean |  |
| `projectId` | string |  |
| `status` | string |  |
| `storageType` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Openlayer API, this operation is `GET /inference-pipelines/:inferencePipelineId` (base URL `https://api.openlayer.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inference-pipeline.md) for the provider-specific parameters and requirements.

