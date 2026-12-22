# Twitch: List Channel Information

Retrieves broadcaster channel information from Twitch.

```
POST https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-channel-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twitch `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-channel-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "broadcasterId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-channel-information/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "broadcasterId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `broadcasterId` | string | yes | The ID of the broadcaster whose channel you want to get. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "broadcasterId": "string",
      "broadcasterLanguage": "string",
      "broadcasterLogin": "string",
      "broadcasterName": "Ava Chen",
      "delay": 1,
      "gameId": "string",
      "gameName": "Ava Chen",
      "isBrandedContent": true,
      "tags": [
        "string"
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `broadcasterId` | string |  |
| `broadcasterLanguage` | string |  |
| `broadcasterLogin` | string |  |
| `broadcasterName` | string |  |
| `delay` | number |  |
| `gameId` | string |  |
| `gameName` | string |  |
| `isBrandedContent` | boolean |  |
| `tags[]` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Twitch API, this operation is `GET /channels` (base URL `https://api.twitch.tv/helix`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channel-information.md) for the provider-specific parameters and requirements.

