# Notifyre SMS: Get SMS Reply V2

Retrieves an SMS reply from Notifyre with V2 fields.

```
POST https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/get-sms-reply-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notifyre SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/get-sms-reply-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "replyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/get-sms-reply-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "replyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `replyId` | string | yes | Reply identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "receivedDateUtc": 1,
      "recipientID": "string",
      "replyID": "string",
      "senderNumber": "string",
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Reply message body. |
| `receivedDateUtc` | number | UTC timestamp when the reply was received. |
| `recipientID` | string | Recipient identifier associated with the reply. |
| `replyID` | string | Reply identifier. |
| `senderNumber` | string | Originating sender number. |
| `subject` | string | Reply subject when present. |

## Native endpoint

Through the native Notifyre SMS API, this operation is `GET /sms/received/:replyId/v2` (base URL `https://api.notifyre.com/20220711`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sms-reply-v2.md) for the provider-specific parameters and requirements.

