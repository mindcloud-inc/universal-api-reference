# AssemblyAI: Get Transcript Paragraphs

Retrieves paragraph segments from an AssemblyAI transcript.

```
POST https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/get-transcript-paragraphs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AssemblyAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/get-transcript-paragraphs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transcriptId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/get-transcript-paragraphs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transcriptId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transcriptId` | string | yes | The transcript ID to retrieve paragraphs for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audioDuration": 1,
      "confidence": 1,
      "id": "string",
      "paragraphs": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audioDuration` | number |  |
| `confidence` | number |  |
| `id` | string |  |
| `paragraphs[]` | array<object> |  |
| `paragraphs[].confidence` | number |  |
| `paragraphs[].end` | number |  |
| `paragraphs[].start` | number |  |
| `paragraphs[].text` | string |  |
| `paragraphs[].words[]` | array<object> |  |
| `paragraphs[].words[].confidence` | number |  |
| `paragraphs[].words[].end` | number |  |
| `paragraphs[].words[].start` | number |  |
| `paragraphs[].words[].text` | string |  |

## Native endpoint

Through the native AssemblyAI API, this operation is `GET /v2/transcript/:transcript_id/paragraphs` (base URL `https://api.assemblyai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transcript-paragraphs.md) for the provider-specific parameters and requirements.

