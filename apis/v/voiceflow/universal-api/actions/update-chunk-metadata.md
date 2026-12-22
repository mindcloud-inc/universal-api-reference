# Voiceflow: Update Chunk Metadata

Updates chunk metadata in Voiceflow's knowledge base.

```
POST https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/update-chunk-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voiceflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/update-chunk-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "69c5818ee08900f39366946a",
    "chunkId": "d48e3006-021d-4c9f-9eb7-9442546a131a",
    "data": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/update-chunk-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "69c5818ee08900f39366946a",
      "chunkId": "d48e3006-021d-4c9f-9eb7-9442546a131a",
      "data": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | string | yes | ID of the document to target. Example: `69c5818ee08900f39366946a`. |
| `chunkId` | string | yes | ID of the document chunk to target. Example: `d48e3006-021d-4c9f-9eb7-9442546a131a`. |
| `data` | object | yes | Chunk metadata update payload nested under the top-level data field. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "data": {
          "name": "Ava Chen",
          "refreshRate": "string",
          "type": "string",
          "url": "https://example.com"
        },
        "documentID": "string",
        "status": {
          "type": "string"
        },
        "updatedAt": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.data.name` | string | Display name for the document. |
| `data.data.refreshRate` | string | Configured refresh cadence for the document. |
| `data.data.type` | string | Document source type. |
| `data.data.url` | string | Source URL for the document. |
| `data.documentID` | string | ID of the document that owns the updated chunk. |
| `data.status.type` | string | Current indexing status for the document after the chunk update. |
| `data.updatedAt` | date | When the chunk metadata update completed. |

## Native endpoint

Through the native Voiceflow API, this operation is `PATCH https://realtime-api.voiceflow.com/v1alpha1/public/knowledge-base/document/:documentId/chunk/:chunkId` (base URL `https://general-runtime.voiceflow.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-chunk-metadata.md) for the provider-specific parameters and requirements.

