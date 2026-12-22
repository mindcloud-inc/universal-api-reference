# Tisane Labs: Analyze Text

Analyzes input text in Tisane Labs.

```
POST https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/analyze-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tisane Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/analyze-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language": "en",
    "content": "Hello Tisane API!"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/analyze-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language": "en",
      "content": "Hello Tisane API!"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language` | string | yes | Language code for the text to analyze. Example: `en`. |
| `content` | string | yes | Text content to analyze. Example: `Hello Tisane API!`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `settings` | object | no | Optional Tisane analysis settings object. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abuse": [
        {}
      ],
      "entities_summary": [
        {}
      ],
      "language": "string",
      "memory": {},
      "sentence_list": [
        {}
      ],
      "sentiment_expressions": [
        {}
      ],
      "text": "string",
      "topics": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abuse` | array<object> | Problematic content snippets. |
| `entities_summary` | array<object> | Detected named entities. |
| `language` | string | Detected or specified language code. |
| `memory` | object | Analysis state when requested. |
| `sentence_list` | array<object> | Sentence, word, and parse details when requested. |
| `sentiment_expressions` | array<object> | Detected sentiment snippets. |
| `text` | string | Input text. |
| `topics` | array<string> | Detected topics. |

## Native endpoint

Through the native Tisane Labs API, this operation is `POST /parse` (base URL `https://api.tisane.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-text.md) for the provider-specific parameters and requirements.

