# Extracta.ai: Get Extraction File Results

Retrieves extraction file results from Extracta.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/extractaai/actions/get-extraction-file-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extracta.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extractaai/actions/get-extraction-file-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "extractionId": "string",
    "batchId": "string",
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extractaai/actions/get-extraction-file-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "extractionId": "string",
      "batchId": "string",
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `extractionId` | string | yes | Unique identifier for the extraction. |
| `batchId` | string | yes | Unique identifier for the batch. |
| `fileId` | string | yes | Unique identifier for the file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchId": "string",
      "extractionId": "string",
      "fileId": "string",
      "files": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchId` | string |  |
| `extractionId` | string |  |
| `fileId` | string |  |
| `files` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native Extracta.ai API, this operation is `POST /getBatchResults` (base URL `https://api.extracta.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-extraction-file-results.md) for the provider-specific parameters and requirements.

