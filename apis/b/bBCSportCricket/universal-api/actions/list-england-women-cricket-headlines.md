# BBC Sport - Cricket: List England Women Cricket Headlines

Retrieves BBC Sport England women's cricket headlines.

```
POST https://connect.mindcloud.co/v2/universal/apps/bBCSportCricket/actions/list-england-women-cricket-headlines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BBC Sport - Cricket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bBCSportCricket/actions/list-england-women-cricket-headlines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bBCSportCricket/actions/list-england-women-cricket-headlines/run', {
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
      "id": "string",
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | BBC summary or standfirst. |
| `id` | string | Stable BBC item identifier. |
| `publishedAt` | date | Publication timestamp when present. |
| `title` | string | BBC headline title. |
| `url` | string | Canonical BBC article or media URL. |

## Native endpoint

Through the native BBC Sport - Cricket API, this operation is `GET /sport/cricket/teams/england-women/rss.xml` (base URL `https://feeds.bbci.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-england-women-cricket-headlines.md) for the provider-specific parameters and requirements.

