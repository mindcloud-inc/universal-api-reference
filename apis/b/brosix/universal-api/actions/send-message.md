# Brosix: Send Message

Creates a new message in Brosix for a user or chat room.

```
POST https://connect.mindcloud.co/v2/universal/apps/brosix/actions/send-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brosix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brosix/actions/send-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "message": "MindCloud test message"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brosix/actions/send-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "message": "MindCloud test message"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `message` | string | yes | The text to send to the configured Brosix channel. Example: `MindCloud test message`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | number | Provider result code returned by Brosix for the send request. |

## Native endpoint

Through the native Brosix API, this operation is `POST /message/send/` (base URL `https://box-n2.brosix.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-message.md) for the provider-specific parameters and requirements.

