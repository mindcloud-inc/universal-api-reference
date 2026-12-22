# Twitch: Get Chat Settings

Retrieves channel chat settings from Twitch.

```
POST https://connect.mindcloud.co/v2/universal/apps/twitch/actions/get-chat-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twitch `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twitch/actions/get-chat-settings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twitch/actions/get-chat-settings/run', {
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
| `broadcasterId` | string | yes | The ID of the broadcaster whose chat settings you want to get. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `moderatorId` | string | no | The ID of a moderator in the broadcaster’s channel. Include this only when you need the non-moderator chat delay fields. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "broadcasterId": "string",
      "emoteMode": true,
      "followerMode": true,
      "followerModeDuration": {},
      "slowMode": true,
      "slowModeWaitTime": {},
      "subscriberMode": true,
      "uniqueChatMode": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `broadcasterId` | string |  |
| `emoteMode` | boolean |  |
| `followerMode` | boolean |  |
| `followerModeDuration` | object |  |
| `slowMode` | boolean |  |
| `slowModeWaitTime` | object |  |
| `subscriberMode` | boolean |  |
| `uniqueChatMode` | boolean |  |

## Native endpoint

Through the native Twitch API, this operation is `GET /chat/settings` (base URL `https://api.twitch.tv/helix`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-chat-settings.md) for the provider-specific parameters and requirements.

