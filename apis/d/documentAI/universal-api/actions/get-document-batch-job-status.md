# Document AI: Get Document Batch Job Status

Retrieves the status and result of a Document AI batch job.

```
POST https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/get-document-batch-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/get-document-batch-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "AsyncJobID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/get-document-batch-job-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "AsyncJobID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `AsyncJobID` | string | yes | Cloudmersive async batch job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asyncJobID": "string",
      "asyncJobStatus": "string",
      "errorMessage": "string",
      "extractClassificationResult": {},
      "extractFieldsAndTablesResult": {},
      "extractFieldsResult": {},
      "extractTextResult": {},
      "successful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asyncJobID` | string | Cloudmersive asynchronous job ID. |
| `asyncJobStatus` | string | Current async job status. |
| `errorMessage` | string | Provider error message when available. |
| `extractClassificationResult` | object | Completed classification result when available. |
| `extractFieldsAndTablesResult` | object | Completed fields and tables result when available. |
| `extractFieldsResult` | object | Completed field extraction result when available. |
| `extractTextResult` | object | Completed text extraction result when available. |
| `successful` | boolean | Whether the job status request succeeded. |

## Native endpoint

Through the native Document AI API, this operation is `GET /document-ai/document/batch-job/batch-job/status` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-batch-job-status.md) for the provider-specific parameters and requirements.

