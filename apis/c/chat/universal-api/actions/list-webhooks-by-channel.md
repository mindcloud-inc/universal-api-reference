# 2Chat: List Webhooks By Channel

Retrieves webhook subscriptions for a 2Chat channel.

```
POST https://connect.mindcloud.co/v2/universal/apps/chat/actions/list-webhooks-by-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Chat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chat/actions/list-webhooks-by-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chat/actions/list-webhooks-by-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelUuid` | string | yes | The UUID of the channel to list webhook subscriptions for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean |  |

## Native endpoint

Through the native 2Chat API, this operation is `GET /webhooks/channel/:channel_uuid` (base URL `https://api.p.2chat.io/open`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhooks-by-channel.md) for the provider-specific parameters and requirements.

