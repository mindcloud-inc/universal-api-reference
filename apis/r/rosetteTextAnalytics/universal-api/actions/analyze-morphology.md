# Rosette Text Analytics: Analyze Morphology



```
POST https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/analyze-morphology/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rosette Text Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/analyze-morphology/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "morphoFeature": "complete"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/analyze-morphology/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "morphoFeature": "complete"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | no | Text to process. |
| `contentUri` | string | no | URI to accessible content. Mutually exclusive with content. |
| `language` | string | no | Three-letter ISO 639-3 language code. |
| `morphoFeature` | string | yes | Morphology feature path segment. Use complete for all supported morphology features. Default: `complete`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "compoundComponents": [
        "string"
      ],
      "hanReadings": [
        "string"
      ],
      "lemmas": [
        "string"
      ],
      "posTags": [
        "string"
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
| `compoundComponents` | array<string> |  |
| `hanReadings` | array<string> |  |
| `lemmas` | array<string> |  |
| `posTags` | array<string> |  |
| `tokens` | array<string> |  |

## Native endpoint

Through the native Rosette Text Analytics API, this operation is `POST /morphology/:morphoFeature` (base URL `https://api.rosette.com/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-morphology.md) for the provider-specific parameters and requirements.

