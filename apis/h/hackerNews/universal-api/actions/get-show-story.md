# Hacker News: Get Show Story

Retrieves a Show HN story from Hacker News.

```
POST https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-show-story/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hacker News `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-show-story/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "47702791"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-show-story/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "47702791"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Numeric Hacker News item ID. Default: `47702791`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "by": "string",
      "descendants": 1,
      "id": 1,
      "kids": [
        1
      ],
      "score": 1,
      "text": "string",
      "time": 1,
      "title": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `by` | string |  |
| `descendants` | number |  |
| `id` | number |  |
| `kids` | array<number> |  |
| `score` | number |  |
| `text` | string |  |
| `time` | number |  |
| `title` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Hacker News API, this operation is `GET /item/:id.json` (base URL `https://hacker-news.firebaseio.com/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-show-story.md) for the provider-specific parameters and requirements.

