# Growby: Send Text Reply Message

Sends a text reply message through Growby.

```
POST https://connect.mindcloud.co/v2/universal/apps/growby/actions/send-text-reply-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Growby `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growby/actions/send-text-reply-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growby/actions/send-text-reply-message/run', {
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
| `from` | string | no | Approved WhatsApp sender number. |
| `messageId` | string | no | Incoming WhatsApp message ID you are replying to. |
| `password` | string | no | Growby password for the v1 reply API. |
| `text` | string | no | Reply message text. |
| `to` | string | no | Recipient phone number with country code. |
| `type` | string | no | This action sends a text reply message. |
| `username` | string | no | Growby username for the v1 reply API. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Growby API returns.

## Native endpoint

Through the native Growby API, this operation is `POST /v1/reply-messages` (base URL `https://api.growby.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-text-reply-message.md) for the provider-specific parameters and requirements.

