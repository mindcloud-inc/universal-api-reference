# Sapling: Detect AI-Generated Text

Detects whether text is AI-generated with Sapling.

```
POST https://connect.mindcloud.co/v2/universal/apps/sapling/actions/detect-ai-generated-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sapling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sapling/actions/detect-ai-generated-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sapling/actions/detect-ai-generated-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Text to run AI detection on. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "score": 1,
      "sentence_scores": [
        {}
      ],
      "text": "string",
      "token_probs": [
        1
      ],
      "tokens": [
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
| `score` | number | Overall AI-generation probability score. |
| `sentence_scores` | array<object> | Per-sentence AI-generation scores. |
| `text` | string | Analyzed input text. |
| `token_probs` | array<number> | Per-token probabilities. |
| `tokens` | array<string> | Tokenized input text. |

## Native endpoint

Through the native Sapling API, this operation is `POST /api/v1/aidetect` (base URL `https://api.sapling.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-ai-generated-text.md) for the provider-specific parameters and requirements.

