# Koncile OCR: Download Files Batch



```
POST https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/download-files-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Koncile OCR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/download-files-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/download-files-batch/run', {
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
| `document_ids[]` | array<number> | no | A list of document IDs to download as a ZIP archive. Accepts multiple values as an array. |
| `task_ids[]` | array<string> | no | A list of task IDs to resolve and download as a ZIP archive. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "document_ids": [
        1
      ],
      "task_ids": [
        "string"
      ],
      "zip_content": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `document_ids` | array<number> | The requested document identifiers included in the ZIP batch. |
| `task_ids` | array<string> | The requested task identifiers included in the ZIP batch. |
| `zip_content` | string | The ZIP archive content returned by the endpoint. |

## Native endpoint

Through the native Koncile OCR API, this operation is `POST /fetch_files_batch` (base URL `https://api.koncile.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-files-batch.md) for the provider-specific parameters and requirements.

