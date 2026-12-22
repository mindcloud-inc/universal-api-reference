# Rosette Text Analytics: Find Semantically Similar Terms



```
POST https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/find-semantically-similar-terms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rosette Text Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/find-semantically-similar-terms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "string",
    "options.resultLanguages[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/find-semantically-similar-terms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "string",
      "options.resultLanguages[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | yes | Input term or text to compare in semantic space. |
| `language` | string | no | Three-letter ISO 639-3 language code for the input. |
| `options.resultLanguages[]` | array<string> | yes | One or more three-letter language codes to return similar terms in. |
| `options.count` | number | no | Number of similar terms to return per result language, from 1 to 50. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "similarTerms": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `similarTerms` | object |  |

## Native endpoint

Through the native Rosette Text Analytics API, this operation is `POST /semantics/similar` (base URL `https://api.rosette.com/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-semantically-similar-terms.md) for the provider-specific parameters and requirements.

