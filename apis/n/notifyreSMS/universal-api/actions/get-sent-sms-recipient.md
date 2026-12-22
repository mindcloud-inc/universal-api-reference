# Notifyre SMS: Get Sent SMS Recipient

Retrieves sent SMS recipient details from Notifyre.

```
POST https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/get-sent-sms-recipient/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notifyre SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/get-sent-sms-recipient/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "string",
    "recipientId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/get-sent-sms-recipient/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageId": "string",
      "recipientId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageId` | string | yes | Sent message identifier. |
| `recipientId` | string | yes | Recipient identifier on the sent message. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "friendlyID": "string",
      "id": "string",
      "recipient": {},
      "status": "string",
      "totalCost": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `friendlyID` | string | Human-friendly sent SMS reference. |
| `id` | string | Sent SMS record identifier. |
| `recipient` | object | Recipient delivery details. |
| `status` | string | Delivery status for the recipient. |
| `totalCost` | number | Cost for the recipient delivery. |

## Native endpoint

Through the native Notifyre SMS API, this operation is `GET /sms/send/:messageId/recipients/:recipientId` (base URL `https://api.notifyre.com/20220711`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sent-sms-recipient.md) for the provider-specific parameters and requirements.

