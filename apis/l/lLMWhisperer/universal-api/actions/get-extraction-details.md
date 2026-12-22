# LLMWhisperer: Get Extraction Details

Retrieves details for an LLMWhisperer extraction job.

```
POST https://connect.mindcloud.co/v2/universal/apps/lLMWhisperer/actions/get-extraction-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LLMWhisperer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMWhisperer/actions/get-extraction-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "whisperHash": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lLMWhisperer/actions/get-extraction-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "whisperHash": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `whisperHash` | string | yes | Extraction job hash returned by the extraction API. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completed_at": "string",
      "mode": "string",
      "processed_pages": 1,
      "processing_started_at": "string",
      "processing_time_in_seconds": 1,
      "requested_pages": 1,
      "tag": "string",
      "total_pages": 1,
      "upload_file_size_in_kb": 1,
      "whisper_hash": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed_at` | string |  |
| `mode` | string |  |
| `processed_pages` | number |  |
| `processing_started_at` | string |  |
| `processing_time_in_seconds` | number |  |
| `requested_pages` | number |  |
| `tag` | string |  |
| `total_pages` | number |  |
| `upload_file_size_in_kb` | number |  |
| `whisper_hash` | string |  |

## Native endpoint

Through the native LLMWhisperer API, this operation is `GET /whisper-detail` (base URL `https://llmwhisperer-api.us-central.unstract.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-extraction-details.md) for the provider-specific parameters and requirements.

