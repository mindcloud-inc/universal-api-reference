# Vectara: Evaluate Factual Consistency

Evaluates generated text for factual consistency in Vectara.

```
POST https://connect.mindcloud.co/v2/universal/apps/vectara/actions/evaluate-factual-consistency/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vectara `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vectara/actions/evaluate-factual-consistency/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "generatedText": "string",
    "sourceTexts[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vectara/actions/evaluate-factual-consistency/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "generatedText": "string",
      "sourceTexts[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `generatedText` | string | yes | Generated text to evaluate for factual consistency. |
| `sourceTexts[]` | array<string> | yes | Source passages used to verify the generated text. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelParameters` | object | no | Optional model parameters for factual consistency evaluation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "score": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `score` | number | Predicted hallucination likelihood score. |

## Native endpoint

Through the native Vectara API, this operation is `POST /v2/evaluate_factual_consistency` (base URL `https://api.vectara.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/evaluate-factual-consistency.md) for the provider-specific parameters and requirements.

