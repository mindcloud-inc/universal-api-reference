# Sozuri (Kenya) SMS: Send Bulk SMS

Sends bulk SMS messages through Sozuri.

```
POST https://connect.mindcloud.co/v2/universal/apps/sozuriKenyaSMS/actions/send-bulk-sms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sozuri (Kenya) SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sozuriKenyaSMS/actions/send-bulk-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "to": "string",
    "message": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sozuriKenyaSMS/actions/send-bulk-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "to": "string",
      "message": "string",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | The sender ID defined in your project. |
| `to` | string | yes | A comma-separated list of recipient phone numbers in E.164 format. |
| `campaign` | string | no | The campaign name for this message. |
| `message` | string | yes | The SMS content to send. |
| `type` | string | yes | The sender ID type to use: promotional or transactional. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "messageData": {},
      "recipients": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `messageData` | object |  |
| `recipients` | array<object> |  |

## Native endpoint

Through the native Sozuri (Kenya) SMS API, this operation is `POST /messaging` (base URL `https://sozuri.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-bulk-sms.md) for the provider-specific parameters and requirements.

