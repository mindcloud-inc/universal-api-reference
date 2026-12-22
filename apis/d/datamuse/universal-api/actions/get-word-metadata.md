# Datamuse: Get Word Metadata

Retrieves Datamuse metadata for a word by exact spelling.

```
POST https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/get-word-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datamuse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/get-word-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "word": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/get-word-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "word": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `word` | string | yes | Word to look up metadata for. |
| `metadataFlags` | string | no | Metadata flags to include. Datamuse supports d, p, s, r, and f. Default: `dpsrf`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defHeadword": "string",
      "defs": [
        "string"
      ],
      "numSyllables": 1,
      "score": 1,
      "tags": [
        "string"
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
| `defHeadword` | string | Headword for a returned definition entry. |
| `defs` | array<string> | Definitions returned by Datamuse. |
| `numSyllables` | number | Syllable count. |
| `score` | number | Datamuse ranking score. |
| `tags` | array<string> | Part-of-speech, pronunciation, frequency, and query metadata tags. |
| `word` | string | Matched word. |

## Native endpoint

Through the native Datamuse API, this operation is `GET /words` (base URL `https://api.datamuse.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-word-metadata.md) for the provider-specific parameters and requirements.

