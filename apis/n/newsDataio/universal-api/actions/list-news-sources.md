# NewsData.io: List News Sources



```
POST https://connect.mindcloud.co/v2/universal/apps/newsDataio/actions/list-news-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NewsData.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsDataio/actions/list-news-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newsDataio/actions/list-news-sources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | string | no | Category filter for source results. |
| `country` | string | no | Country code filter for source results. |
| `domainUrl` | string | no | Filter sources by one or more domain URLs. |
| `language` | string | no | Language code filter for source results. |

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
| `nextPage` | string | Pagination token for the next page when more results are available; may be empty or null on the last page. |
| `results` | array<object> | Returned source records. |
| `status` | string | Request status. |
| `totalResults` | number | Total number of returned source records in the current response. |

## Native endpoint

Through the native NewsData.io API, this operation is `GET /sources` (base URL `https://newsdata.io/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-news-sources.md) for the provider-specific parameters and requirements.

