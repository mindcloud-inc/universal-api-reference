# Invidious: Search Channel



```
POST https://connect.mindcloud.co/v2/universal/apps/invidious/actions/search-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invidious `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invidious/actions/search-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "UC_x5XG1OV2P6uZZ5FSM9Ttw",
    "query": "ambient music"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invidious/actions/search-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "UC_x5XG1OV2P6uZZ5FSM9Ttw",
      "query": "ambient music"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | Channel UCID. Example: `UC_x5XG1OV2P6uZZ5FSM9Ttw`. |
| `page` | number | no | Channel search page number. Example: `1`. |
| `query` | string | yes | Search text within the channel. Example: `ambient music`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "authorId": "string",
      "title": "string",
      "type": "string",
      "videoId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `authorId` | string |  |
| `title` | string |  |
| `type` | string |  |
| `videoId` | string |  |

## Native endpoint

Through the native Invidious API, this operation is `GET /channels/:ucid/search` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-channel.md) for the provider-specific parameters and requirements.

