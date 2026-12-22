# Discord: Bulk Delete Messages

Deletes multiple messages from a Discord channel.

```
POST https://connect.mindcloud.co/v2/universal/apps/discord/actions/bulk-delete-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discord/actions/bulk-delete-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "messages[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discord/actions/bulk-delete-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "messages[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | ID of the channel containing the messages. |
| `messages[]` | array<string> | yes | List of message IDs to delete (2-100 IDs). |
| `filterOld` | boolean | no | When true, messages older than two weeks are filtered out instead of causing an error. Default: `false`. |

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

Through the native Discord API, this operation is `POST /channels/:channelId/messages/bulk-delete` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-delete-messages.md) for the provider-specific parameters and requirements.

