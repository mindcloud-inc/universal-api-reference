# TopMessage: Send WhatsApp Free-form Reply

Creates a WhatsApp free-form reply in TopMessage.

```
POST https://connect.mindcloud.co/v2/universal/apps/topMessage/actions/send-whats-app-free-form-reply/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TopMessage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topMessage/actions/send-whats-app-free-form-reply/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "to[]": [
      "string"
    ],
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/topMessage/actions/send-whats-app-free-form-reply/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "to[]": ["string"],
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | The sender name or virtual number the message appears to come from. |
| `to[]` | array<string> | yes | One or more recipient phone numbers in international format. |
| `text` | string | yes | The free-form WhatsApp reply content to send. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | The WhatsApp free-form reply returned by TopMessage. |

## Native endpoint

Through the native TopMessage API, this operation is `POST /v1/messages` (base URL `https://api.topmessage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-whats-app-free-form-reply.md) for the provider-specific parameters and requirements.

