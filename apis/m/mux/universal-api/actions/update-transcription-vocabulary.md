# Mux: Update Transcription Vocabulary



```
POST https://connect.mindcloud.co/v2/universal/apps/mux/actions/update-transcription-vocabulary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mux `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mux/actions/update-transcription-vocabulary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phrases[]": [
      "string"
    ],
    "transcriptionVocabularyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mux/actions/update-transcription-vocabulary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phrases[]": ["string"],
      "transcriptionVocabularyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phrases[]` | array<string> | yes | The phrase list for the vocabulary. |
| `transcriptionVocabularyId` | string | yes | The transcription vocabulary ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |

## Native endpoint

Through the native Mux API, this operation is `PUT /video/v1/transcription-vocabularies/{TRANSCRIPTION_VOCABULARY_ID}` (base URL `https://api.mux.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-transcription-vocabulary.md) for the provider-specific parameters and requirements.

