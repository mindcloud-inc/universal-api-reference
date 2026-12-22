# Discord: Delete Own Reaction

Deletes the current user's reaction from a Discord message.

```
POST https://connect.mindcloud.co/v2/universal/apps/discord/actions/delete-own-reaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discord/actions/delete-own-reaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "messageId": "string",
    "emojiName": "party_parrot%3A123456789012345678"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discord/actions/delete-own-reaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "messageId": "string",
      "emojiName": "party_parrot%3A123456789012345678"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | ID of the channel containing the message. |
| `messageId` | string | yes | ID of the message to remove reaction from. |
| `emojiName` | string | yes | Emoji to remove (URL-encoded as required by Discord). Example: `party_parrot%3A123456789012345678`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | Empty response body on success. |

## Native endpoint

Through the native Discord API, this operation is `DELETE /channels/:channelId/messages/:messageId/reactions/:emojiName/@me` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-own-reaction.md) for the provider-specific parameters and requirements.

