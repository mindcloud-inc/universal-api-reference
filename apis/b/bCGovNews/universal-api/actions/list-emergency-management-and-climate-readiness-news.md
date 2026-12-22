# BC Gov News: List Emergency Management and Climate Readiness News

Retrieves Emergency Management and Climate Readiness announcements from BC Gov News.

```
POST https://connect.mindcloud.co/v2/universal/apps/bCGovNews/actions/list-emergency-management-and-climate-readiness-news/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BC Gov News `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bCGovNews/actions/list-emergency-management-and-climate-readiness-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bCGovNews/actions/list-emergency-management-and-climate-readiness-news/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "description": "string",
      "guid": "string",
      "link": "https://example.com",
      "pubDate": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Feed category or ministry. |
| `description` | string | Short release summary. |
| `guid` | string | Stable RSS entry identifier. |
| `link` | string | Release URL. |
| `pubDate` | date | RSS publication date. |
| `title` | string | Release title. |

## Native endpoint

Through the native BC Gov News API, this operation is `GET /ministries/emergency-management-and-climate-readiness/feed` (base URL `https://news.gov.bc.ca`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-emergency-management-and-climate-readiness-news.md) for the provider-specific parameters and requirements.

