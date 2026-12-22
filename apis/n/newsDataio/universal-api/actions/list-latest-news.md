# NewsData.io: List Latest News



```
POST https://connect.mindcloud.co/v2/universal/apps/newsDataio/actions/list-latest-news/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NewsData.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsDataio/actions/list-latest-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newsDataio/actions/list-latest-news/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `category` | string | no | Category filter for latest news results. |
| `country` | string | no | Country code filter for latest news results. |
| `domainUrl` | string | no | Filter latest news by one or more source domain URLs. |
| `language` | string | no | Language code filter for latest news results. |
| `q` | string | no | Keyword or phrase to search for in latest news results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextPage": "string",
      "results": [
        {}
      ],
      "status": "string",
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextPage` | string | Pagination token for the next page when more results are available. |
| `results` | array<object> | Returned news articles. |
| `status` | string | Request status. |
| `totalResults` | number | Total number of matching articles. |

## Native endpoint

Through the native NewsData.io API, this operation is `GET /latest` (base URL `https://newsdata.io/api/1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-latest-news.md) for the provider-specific parameters and requirements.

