# Extracta.ai: Upload Files to Classification Batch

Uploads files to a classification batch in Extracta.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/extractaai/actions/upload-files-to-classification-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extracta.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extractaai/actions/upload-files-to-classification-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "classificationId": "string",
    "batchId": "string",
    "files": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extractaai/actions/upload-files-to-classification-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "classificationId": "string",
      "batchId": "string",
      "files": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `classificationId` | string | yes | Unique identifier for the classification. |
| `batchId` | string | yes | Unique identifier for the batch. |
| `files` | file | yes | One or more files to upload. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchId": "string",
      "classificationId": "string",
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
| `classificationId` | string |  |
| `files` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native Extracta.ai API, this operation is `POST /documentClassification/uploadFiles` (base URL `https://api.extracta.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-files-to-classification-batch.md) for the provider-specific parameters and requirements.

