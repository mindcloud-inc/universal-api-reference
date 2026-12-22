# Pumble: Get Channel

Retrieves a channel from Pumble by ID or name.

```
POST https://connect.mindcloud.co/v2/universal/apps/pumble/actions/get-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pumble `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pumble/actions/get-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pumble/actions/get-channel/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channel` | string | no |  |
| `channelId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": {
        "channelType": "string",
        "description": "string",
        "id": "string",
        "isArchived": true,
        "isHidden": true,
        "isMain": true,
        "isMember": true,
        "lastMessageTimestamp": "string",
        "name": "Ava Chen",
        "timestamp": "string",
        "workspaceId": "string"
      },
      "users": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel.channelType` | string |  |
| `channel.description` | string |  |
| `channel.id` | string |  |
| `channel.isArchived` | boolean |  |
| `channel.isHidden` | boolean |  |
| `channel.isMain` | boolean |  |
| `channel.isMember` | boolean |  |
| `channel.lastMessageTimestamp` | string |  |
| `channel.name` | string |  |
| `channel.timestamp` | string |  |
| `channel.workspaceId` | string |  |
| `users` | array<string> |  |

## Native endpoint

Through the native Pumble API, this operation is `GET /getChannel` (base URL `https://pumble-api-keys.addons.marketplace.cake.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-channel.md) for the provider-specific parameters and requirements.

