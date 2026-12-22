# Datamuse: Find Words By Meaning

Finds words in Datamuse by related meaning.

```
POST https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-words-by-meaning/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datamuse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-words-by-meaning/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "meaning": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-words-by-meaning/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "meaning": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `meaning` | string | yes | Word or phrase that the results should have a similar meaning to. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `topics` | string | no | Optional topic words used to rank meaning results, with at most five words. |
| `spellingPattern` | string | no | Optional spelling pattern to combine with the meaning constraint. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
| `score` | number | Datamuse ranking score when provided. |
| `tags` | array<string> | Optional metadata tags returned by Datamuse. |
| `word` | string | Matching word or phrase. |

## Native endpoint

Through the native Datamuse API, this operation is `GET /words` (base URL `https://api.datamuse.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-words-by-meaning.md) for the provider-specific parameters and requirements.

