# World News API: Search News Sources

Finds news sources in World News API by filter criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/search-news-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a World News API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/search-news-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "cnn"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/search-news-sources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "cnn"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Source name query to match monitored news sources. Default: `cnn`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": 1,
      "sources": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | number | Total number of matching monitored news sources. |
| `sources` | array<object> | Matching news sources. |

## Native endpoint

Through the native World News API API, this operation is `GET /search-news-sources` (base URL `https://api.worldnewsapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-news-sources.md) for the provider-specific parameters and requirements.

