# Landbot: List Message Hooks

Retrieves message hooks for a Landbot channel.

```
POST https://connect.mindcloud.co/v2/universal/apps/landbot/actions/list-message-hooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Landbot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landbot/actions/list-message-hooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/landbot/actions/list-message-hooks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | number | yes | Channel ID whose message hooks to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hooks": [
        [
          "string"
        ]
      ],
      "success": true,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hooks[]` | array<string> |  |
| `success` | boolean |  |
| `total` | number |  |

## Native endpoint

Through the native Landbot API, this operation is `GET /v1/channels/:channel_id/message_hooks/` (base URL `https://api.landbot.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-message-hooks.md) for the provider-specific parameters and requirements.

