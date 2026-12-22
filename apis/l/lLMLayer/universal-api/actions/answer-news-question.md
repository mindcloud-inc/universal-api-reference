# LLMLayer: Answer News Question

Retrieves a news-based answer from LLMLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/answer-news-question/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LLMLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/answer-news-question/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "Ask a news question"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/answer-news-question/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "Ask a news question"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Question or prompt to answer from news sources. Example: `Ask a news question`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answer": "string",
      "images": [
        {}
      ],
      "input_tokens": 1,
      "llmlayer_cost": 1,
      "model_cost": 1,
      "output_tokens": 1,
      "response_time": "string",
      "sources": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer` | string | AI-generated answer text. |
| `images` | array<object> | Related images returned by LLMLayer. |
| `input_tokens` | number | Input token count. |
| `llmlayer_cost` | number | LLMLayer request cost. |
| `model_cost` | number | Underlying model cost. |
| `output_tokens` | number | Output token count. |
| `response_time` | string | Server-side response time. |
| `sources` | array<object> | Supporting sources returned by LLMLayer. |

## Native endpoint

Through the native LLMLayer API, this operation is `POST /api/v2/answer` (base URL `https://api.llmlayer.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/answer-news-question.md) for the provider-specific parameters and requirements.

