# Datamuse: Find Contextual Words

Finds contextual words in Datamuse by sentence context.

```
POST https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-contextual-words/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datamuse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-contextual-words/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leftContext": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-contextual-words/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leftContext": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leftContext` | string | yes | Word immediately to the left of the target word in a sentence. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rightContext` | string | no | Word immediately to the right of the target word in a sentence. |
| `spellingPattern` | string | no | Optional spelling constraint or wildcard pattern for contextual results. |
| `topics` | string | no | Optional topic words to skew results toward, with at most five words. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "score": 1,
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
| `word` | string | Matching word or phrase. |

## Native endpoint

Through the native Datamuse API, this operation is `GET /words` (base URL `https://api.datamuse.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-contextual-words.md) for the provider-specific parameters and requirements.

