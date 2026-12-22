# Texas Legislature: Get Upcoming Senate Committee Meetings RSS Feed

Retrieves upcoming Senate committee meetings from Texas Legislature.

```
POST https://connect.mindcloud.co/v2/universal/apps/texasLegislature/actions/get-upcoming-senate-committee-meetings-rss-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Texas Legislature `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/texasLegislature/actions/get-upcoming-senate-committee-meetings-rss-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/texasLegislature/actions/get-upcoming-senate-committee-meetings-rss-feed/run', {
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
| `description` | string | RSS item summary or description. |
| `guid` | string | RSS item GUID. |
| `link` | string | URL linked by the RSS item. |
| `pubDate` | date | RSS item publication date when present. |
| `title` | string | RSS item title. |

## Native endpoint

Through the native Texas Legislature API, this operation is `GET /MyTLO/RSS/RSS.aspx?Type=upcomingmeetingssenate` (base URL `https://capitol.texas.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-upcoming-senate-committee-meetings-rss-feed.md) for the provider-specific parameters and requirements.

