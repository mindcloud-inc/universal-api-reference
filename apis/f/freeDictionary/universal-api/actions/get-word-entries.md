# Free Dictionary: Get Word Entries



```
POST https://connect.mindcloud.co/v2/universal/apps/freeDictionary/actions/get-word-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Free Dictionary `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freeDictionary/actions/get-word-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language": "string",
    "word": "example: hello"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freeDictionary/actions/get-word-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language": "string",
      "word": "example: hello"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language` | string | yes | Supported language code for the dictionary lookup. Upstream source supports hi, en, en_GB, en_US, es, fr, ja, cs, nl, sk, ru, de, it, ko, pt-BR, ar, and tr. |
| `word` | string | yes | The English word to look up. Example: `example: hello`. |
| `include` | string | no | Optional comma-separated expansions. Use `example` to include full examples arrays in the response where available. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "license": {},
      "meanings": [
        {}
      ],
      "origin": "string",
      "phonetic": "string",
      "phonetics": [
        {}
      ],
      "sourceUrls": [
        "https://example.com"
      ],
      "word": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `license` | object | License metadata for the dictionary content when provided. |
| `meanings` | array<object> | Definitions grouped by part of speech, including examples and synonyms. |
| `origin` | string | The etymological origin when present. |
| `phonetic` | string | A primary phonetic spelling when the API provides one. |
| `phonetics` | array<object> | Pronunciation variants, audio links, and licensing details. |
| `sourceUrls` | array<string> | Source dictionary pages for the returned entries. |
| `word` | string | The requested English word. |

## Native endpoint

Through the native Free Dictionary API, this operation is `GET /api/v2/entries/:language/:word` (base URL `https://api.dictionaryapi.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-word-entries.md) for the provider-specific parameters and requirements.

