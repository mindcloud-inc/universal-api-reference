# Stackoverflow: Search Question Excerpts

Finds question excerpts in Stackoverflow by search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/search-question-excerpts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stackoverflow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/search-question-excerpts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "site": "string",
    "q": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/search-question-excerpts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "site": "string",
      "q": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `site` | string | yes | Stack Exchange site parameter, for example stackoverflow. |
| `q` | string | yes | Full-text search query to excerpt-match. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answer_id": 1,
      "excerpt": "string",
      "item_type": "string",
      "question_id": 1,
      "question_score": 1,
      "score": 1,
      "tags": [
        "string"
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer_id` | number |  |
| `excerpt` | string |  |
| `item_type` | string |  |
| `question_id` | number |  |
| `question_score` | number |  |
| `score` | number |  |
| `tags` | array<string> |  |
| `title` | string |  |

## Native endpoint

Through the native Stackoverflow API, this operation is `GET /search/excerpts` (base URL `https://api.stackexchange.com/2.3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-question-excerpts.md) for the provider-specific parameters and requirements.

