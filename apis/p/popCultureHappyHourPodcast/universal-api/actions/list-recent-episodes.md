# Pop Culture Happy Hour Podcast: List Recent Episodes

Retrieves recent podcast episodes from Pop Culture Happy Hour Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/popCultureHappyHourPodcast/actions/list-recent-episodes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pop Culture Happy Hour Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/popCultureHappyHourPodcast/actions/list-recent-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/popCultureHappyHourPodcast/actions/list-recent-episodes/run', {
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
      "duration": 1,
      "enclosure": {},
      "encoded": "string",
      "episodeType": "string",
      "explicit": "string",
      "guid": "string",
      "image": {},
      "link": "https://example.com",
      "pubDate": "2026-05-07T12:00:00.000Z",
      "thumbnail": {},
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `duration` | number |  |
| `enclosure` | object |  |
| `encoded` | string |  |
| `episodeType` | string |  |
| `explicit` | string |  |
| `guid` | string |  |
| `image` | object |  |
| `link` | string |  |
| `pubDate` | date |  |
| `thumbnail` | object |  |
| `title` | string |  |

## Native endpoint

Through the native Pop Culture Happy Hour Podcast API, this operation is `GET /podcast.xml` (base URL `https://feeds.npr.org/510282/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recent-episodes.md) for the provider-specific parameters and requirements.

