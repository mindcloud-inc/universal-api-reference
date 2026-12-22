# Google Cloud Document AI: Process Document With Processor Version

Processes a document with a Google Cloud Document AI processor version.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleCloudDocumentAI/actions/process-document-with-processor-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Cloud Document AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudDocumentAI/actions/process-document-with-processor-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "processorsId": "string",
    "processorVersionsId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleCloudDocumentAI/actions/process-document-with-processor-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "processorsId": "string",
      "processorVersionsId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `processorsId` | string | yes | Document AI processor ID. |
| `processorVersionsId` | string | yes | Processor version ID. |
| `rawDocument` | object | no | Raw document input, including content and MIME type. |
| `gcsDocument` | object | no | Google Cloud Storage document input. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inlineDocument` | object | no | Inline Document AI document object. |
| `skipHumanReview` | boolean | no | Whether to skip human review for this request. |
| `fieldMask` | string | no | Field mask selecting which document fields to return. |
| `processOptions` | object | no | Optional processing configuration. |
| `labels` | object | no | Request labels to attach to processing metadata. |
| `imagelessMode` | boolean | no | Whether to omit image content from the response. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Google Cloud Document AI API returns.

## Native endpoint

Through the native Google Cloud Document AI API, this operation is `POST /v1/projects/:projectsId/locations/:locationsId/processors/:processorsId/processorVersions/:processorVersionsId:process` (base URL `https://documentai.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/process-document-with-processor-version.md) for the provider-specific parameters and requirements.

