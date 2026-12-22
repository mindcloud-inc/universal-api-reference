# Vectara: Correct Hallucinations

Corrects hallucinations in generated text with Vectara.

```
POST https://connect.mindcloud.co/v2/universal/apps/vectara/actions/correct-hallucinations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vectara `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vectara/actions/correct-hallucinations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "generatedText": "string",
    "documents[]": [
      {}
    ],
    "modelName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vectara/actions/correct-hallucinations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "generatedText": "string",
      "documents[]": [{}],
      "modelName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `generatedText` | string | yes | Generated text to check and correct for hallucinations. |
| `documents[]` | array<object> | yes | Source document objects used for hallucination correction. |
| `modelName` | string | yes | Hallucination correction model name. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Optional query context for correction. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "corrected_text": "string",
      "corrections": [
        {}
      ],
      "model": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `corrected_text` | string | Corrected version of the input text. |
| `corrections` | array<object> | Corrections applied to the generated text. |
| `model` | string | Model used for hallucination correction. |

## Native endpoint

Through the native Vectara API, this operation is `POST /v2/hallucination_correctors/correct_hallucinations` (base URL `https://api.vectara.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/correct-hallucinations.md) for the provider-specific parameters and requirements.

