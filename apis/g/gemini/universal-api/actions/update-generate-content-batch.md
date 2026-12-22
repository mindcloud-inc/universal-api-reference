# Gemini: Update Generate Content Batch

Updates a generate content batch in Gemini.

```
POST https://connect.mindcloud.co/v2/universal/apps/gemini/actions/update-generate-content-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gemini `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gemini/actions/update-generate-content-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gemini/actions/update-generate-content-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Batch operation token without `batches/` prefix, for example `1234567890:updateGenerateContentBatch`. |
| `model` | string | no | Model used by the batch. |
| `displayName` | string | no | Human-readable name for the batch. |
| `inputConfig` | object | no | Batch input configuration object. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `updateMask` | string | no | Comma-separated field mask for fields to update. |
| `priority` | string | no | Optional batch scheduling priority. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchStats": {},
      "createTime": "string",
      "displayName": "Ava Chen",
      "endTime": "string",
      "inputConfig": {},
      "model": "string",
      "name": "Ava Chen",
      "output": {},
      "priority": "string",
      "state": "string",
      "updateTime": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchStats` | object | Batch-level processing counters. |
| `createTime` | string | Batch creation timestamp. |
| `displayName` | string | Human-readable batch name. |
| `endTime` | string | Batch completion timestamp. |
| `inputConfig` | object | Input configuration for the batch. |
| `model` | string | Model used by the batch. |
| `name` | string | Batch resource name. |
| `output` | object | Batch output payload. |
| `priority` | string | Batch scheduling priority. |
| `state` | string | Current batch state. |
| `updateTime` | string | Batch update timestamp. |

## Native endpoint

Through the native Gemini API, this operation is `PATCH v1beta/batches/:name` (base URL `https://generativelanguage.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-generate-content-batch.md) for the provider-specific parameters and requirements.

