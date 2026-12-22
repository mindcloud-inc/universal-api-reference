# Influencers.club: List Discovery YouTube Topics

Retrieves YouTube discovery topics from Influencers.club.

```
POST https://connect.mindcloud.co/v2/universal/apps/influencersclub/actions/list-discovery-youtube-topics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Influencers.club `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/influencersclub/actions/list-discovery-youtube-topics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/influencersclub/actions/list-discovery-youtube-topics/run', {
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
      "sub_topic_details": [
        "string"
      ],
      "topic_details": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `sub_topic_details` | array<string> | Subtopics under this YouTube topic. |
| `topic_details` | string | Top-level YouTube topic. |

## Native endpoint

Through the native Influencers.club API, this operation is `GET /public/v1/discovery/classifier/yt-topics/` (base URL `https://api-dashboard.influencers.club`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-discovery-youtube-topics.md) for the provider-specific parameters and requirements.

