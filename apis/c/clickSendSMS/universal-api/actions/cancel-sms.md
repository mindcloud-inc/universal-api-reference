# ClickSend SMS: Cancel SMS

Cancels an SMS message in ClickSend SMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/clickSendSMS/actions/cancel-sms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickSend SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickSendSMS/actions/cancel-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "message_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickSendSMS/actions/cancel-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "message_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `message_id` | string | yes | Outbound message identifier to cancel. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "httpCode": "string",
      "responseCode": "string",
      "responseMsg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `httpCode` | string | HTTP code returned by ClickSend for the cancel request. |
| `responseCode` | string | ClickSend response code for the cancel request. |
| `responseMsg` | string | Outcome message for the cancel request. |

## Native endpoint

Through the native ClickSend SMS API, this operation is `PUT /v3/sms/:message_id/cancel` (base URL `https://rest.clicksend.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-sms.md) for the provider-specific parameters and requirements.

