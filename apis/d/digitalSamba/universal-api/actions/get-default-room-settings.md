# Digital Samba: Get default room settings

Retrieves default room settings from Digital Samba.

```
POST https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-default-room-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digital Samba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-default-room-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-default-room-settings/run', {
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
      "audioOnJoinEnabled": true,
      "backgroundColor": "string",
      "chatEnabled": true,
      "domain": "string",
      "fullScreenEnabled": true,
      "id": "string",
      "isLocked": true,
      "language": "string",
      "languageSelectionEnabled": true,
      "minimizeOwnTileEnabled": true,
      "ownerId": "string",
      "paletteMode": "string",
      "participantsListEnabled": true,
      "pinEnabled": true,
      "primaryColor": "string",
      "privateChatEnabled": true,
      "privateGroupChatEnabled": true,
      "privateGroupChatName": "Ava Chen",
      "screenshareEnabled": true,
      "toolbarColor": "string",
      "toolbarEnabled": true,
      "toolbarPosition": "string",
      "topbarEnabled": true,
      "videoOnJoinEnabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audioOnJoinEnabled` | boolean |  |
| `backgroundColor` | string |  |
| `chatEnabled` | boolean |  |
| `domain` | string |  |
| `fullScreenEnabled` | boolean |  |
| `id` | string |  |
| `isLocked` | boolean |  |
| `language` | string |  |
| `languageSelectionEnabled` | boolean |  |
| `minimizeOwnTileEnabled` | boolean |  |
| `ownerId` | string |  |
| `paletteMode` | string |  |
| `participantsListEnabled` | boolean |  |
| `pinEnabled` | boolean |  |
| `primaryColor` | string |  |
| `privateChatEnabled` | boolean |  |
| `privateGroupChatEnabled` | boolean |  |
| `privateGroupChatName` | string |  |
| `screenshareEnabled` | boolean |  |
| `toolbarColor` | string |  |
| `toolbarEnabled` | boolean |  |
| `toolbarPosition` | string |  |
| `topbarEnabled` | boolean |  |
| `videoOnJoinEnabled` | boolean |  |

## Native endpoint

Through the native Digital Samba API, this operation is `GET /` (base URL `https://api.digitalsamba.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-default-room-settings.md) for the provider-specific parameters and requirements.

