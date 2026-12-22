# Code Switch Podcast: Get Podcast Feed

Retrieves the Code Switch podcast RSS feed from NPR.

```
POST https://connect.mindcloud.co/v2/universal/apps/codeSwitchPodcast/actions/get-podcast-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Code Switch Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeSwitchPodcast/actions/get-podcast-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeSwitchPodcast/actions/get-podcast-feed/run', {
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
      "data": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | Raw NPR RSS XML payload for the Code Switch podcast feed. |
| `success` | boolean | Whether the feed request succeeded. |

## Native endpoint

Through the native Code Switch Podcast API, this operation is `GET /510312/podcast.xml` (base URL `https://feeds.npr.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-podcast-feed.md) for the provider-specific parameters and requirements.

