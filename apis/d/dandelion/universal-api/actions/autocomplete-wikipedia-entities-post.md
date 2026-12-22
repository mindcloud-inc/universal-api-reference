# Dandelion: Autocomplete Wikipedia Entities via HTTP POST

Autocompletes Wikipedia entities in Dandelion via HTTP POST.

```
POST https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/autocomplete-wikipedia-entities-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dandelion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/autocomplete-wikipedia-entities-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string",
    "lang": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/autocomplete-wikipedia-entities-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string",
      "lang": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Search text to autocomplete against Wikipedia. |
| `lang` | string | yes | Language of the input text. |
| `limit` | number | no | Restrict results to the first N matches. |
| `offset` | number | no | Start listing results from this index. |
| `include` | string | no | Comma-separated list of extra entity fields to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "entities": [
        {}
      ],
      "lang": "string",
      "query": "string",
      "time": 1,
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `entities` | array<object> |  |
| `lang` | string |  |
| `query` | string |  |
| `time` | number |  |
| `timestamp` | string |  |

## Native endpoint

Through the native Dandelion API, this operation is `POST /datagraph/wikisearch/v1` (base URL `https://api.dandelion.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/autocomplete-wikipedia-entities-post.md) for the provider-specific parameters and requirements.

