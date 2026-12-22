# TXT Werk: Extract Lexicon Entities

Retrieves lexicon entities from text in TXT Werk.

```
POST https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/extract-lexicon-entities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TXT Werk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/extract-lexicon-entities/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/extract-lexicon-entities/run', {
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
| `text` | string | yes |  |
| `language` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "language": "string",
      "lexiconEntities": [
        {
          "confidence": 1,
          "end": 1,
          "label": "string",
          "relevance": 1,
          "start": 1,
          "surface": "string",
          "type": "string",
          "uri": "string"
        }
      ],
      "text": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `language` | string |  |
| `lexiconEntities[].confidence` | number |  |
| `lexiconEntities[].end` | number |  |
| `lexiconEntities[].label` | string |  |
| `lexiconEntities[].relevance` | number |  |
| `lexiconEntities[].start` | number |  |
| `lexiconEntities[].surface` | string |  |
| `lexiconEntities[].type` | string |  |
| `lexiconEntities[].uri` | string |  |
| `text` | string |  |
| `timestamp` | number |  |

## Native endpoint

Through the native TXT Werk API, this operation is `POST /rest/txt/analyzer` (base URL `https://api.txtwerk.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-lexicon-entities.md) for the provider-specific parameters and requirements.

