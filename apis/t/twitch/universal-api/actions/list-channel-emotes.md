# Twitch: List Channel Emotes

Retrieves channel emote records from Twitch.

```
POST https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-channel-emotes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twitch `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-channel-emotes/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-channel-emotes/run', {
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
| `broadcasterId` | string | yes | An ID that identifies the broadcaster whose emotes you want to get. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emoteSetId": "string",
      "emoteType": "string",
      "format": [
        "string"
      ],
      "id": "string",
      "name": "Ava Chen",
      "scale": [
        "string"
      ],
      "themeMode": [
        "string"
      ],
      "tier": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emoteSetId` | string |  |
| `emoteType` | string |  |
| `format[]` | string |  |
| `id` | string |  |
| `name` | string |  |
| `scale[]` | string |  |
| `themeMode[]` | string |  |
| `tier` | string |  |

## Native endpoint

Through the native Twitch API, this operation is `GET /chat/emotes` (base URL `https://api.twitch.tv/helix`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channel-emotes.md) for the provider-specific parameters and requirements.

