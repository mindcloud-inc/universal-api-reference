# Chatforma: Send Existing Message To Segment

Sends an existing message to a Chatforma segment.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatforma/actions/send-existing-message-to-segment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatforma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatforma/actions/send-existing-message-to-segment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": 1,
    "segmentId": 1,
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatforma/actions/send-existing-message-to-segment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": 1,
      "segmentId": 1,
      "messageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | number | yes |  |
| `segmentId` | number | yes |  |
| `messageId` | string | yes |  |
| `runAt` | string | no | Start date; if omitted, Chatforma sends immediately. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Chatforma API returns.

## Native endpoint

Through the native Chatforma API, this operation is `POST /bots/:botId/segments/:segmentId/message/:messageId` (base URL `https://api.pro.chatforma.com/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-existing-message-to-segment.md) for the provider-specific parameters and requirements.

