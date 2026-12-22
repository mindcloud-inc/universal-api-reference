# Notifyre SMS: Get Sent SMS

Retrieves a sent SMS message from Notifyre.

```
POST https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/get-sent-sms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notifyre SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/get-sent-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notifyreSMS/actions/get-sent-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `messageId` | string | yes | Sent message identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "friendlyID": "string",
      "id": "string",
      "recipients": [
        {}
      ],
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
| `friendlyID` | string | Human-friendly message reference. |
| `id` | string | SMS message identifier. |
| `recipients` | array<object> | Recipients for the SMS message. |
| `status` | string | Overall message status. |
| `totalCost` | number | Total cost for the SMS message. |

## Native endpoint

Through the native Notifyre SMS API, this operation is `GET /sms/send/:messageId` (base URL `https://api.notifyre.com/20220711`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sent-sms.md) for the provider-specific parameters and requirements.

