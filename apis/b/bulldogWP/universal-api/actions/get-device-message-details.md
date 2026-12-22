# Bulldog-WP: Get message details

Retrieves message details from Bulldog-WP.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-device-message-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bulldog-WP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-device-message-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "string",
    "messageWid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-device-message-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceId": "string",
      "messageWid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceId` | string | yes | WhatsApp number device ID from Bulldog WP. |
| `messageWid` | string | yes | WhatsApp message ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agent": {},
      "chat": {},
      "chatWid": "string",
      "device": {},
      "flow": "string",
      "from": "string",
      "mtype": "string",
      "params": {},
      "reference": "string",
      "trigger": "string",
      "wid": "string",
      "widFull": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agent` | object |  |
| `chat` | object |  |
| `chatWid` | string |  |
| `device` | object |  |
| `flow` | string |  |
| `from` | string |  |
| `mtype` | string |  |
| `params` | object |  |
| `reference` | string |  |
| `trigger` | string |  |
| `wid` | string |  |
| `widFull` | string |  |

## Native endpoint

Through the native Bulldog-WP API, this operation is `GET /chat/{deviceId}/messages/{messageWid}` (base URL `https://api.bulldog-wp.co.il/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-device-message-details.md) for the provider-specific parameters and requirements.

