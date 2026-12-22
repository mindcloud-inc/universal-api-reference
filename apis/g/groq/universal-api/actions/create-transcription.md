# Groq: Create Transcription

Creates a transcription from audio in Groq.

```
POST https://connect.mindcloud.co/v2/universal/apps/groq/actions/create-transcription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Groq `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/groq/actions/create-transcription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/groq/actions/create-transcription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | file | no |  |
| `model` | string | yes |  |
| `responseFormat` | list | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | no |  |
| `prompt` | string | no |  |
| `language` | string | no |  |
| `temperature` | number | no |  |
| `timestampGranularities[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "text": "string",
      "xGroq": {
        "id": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `text` | string |  |
| `xGroq.id` | string |  |

## Native endpoint

Through the native Groq API, this operation is `POST /openai/v1/audio/transcriptions` (base URL `https://api.groq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-transcription.md) for the provider-specific parameters and requirements.

