# Mocean API: Send SMS With Delivery Report



```
POST https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/send-sms-with-delivery-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mocean API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/send-sms-with-delivery-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recipient": "string",
    "sender": "string",
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/send-sms-with-delivery-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recipient": "string",
      "sender": "string",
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
| `deliveryReportUrl` | string | no | Webhook URL for delivery reports. |
| `recipient` | string | yes | Recipient phone number with country code. |
| `sender` | string | yes | SMS sender ID. |
| `text` | string | yes | SMS message text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errMsg": "string",
      "messages": [
        {
          "errMsg": "string",
          "msgid": "string",
          "receiver": "string",
          "status": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errMsg` | string |  |
| `messages` | array<object> |  |
| `messages[].errMsg` | string |  |
| `messages[].msgid` | string |  |
| `messages[].receiver` | string |  |
| `messages[].status` | number |  |

## Native endpoint

Through the native Mocean API API, this operation is `POST /rest/2/sms?mocean-resp-format=json&mocean-dlr-mask=1` (base URL `https://rest.moceanapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-sms-with-delivery-report.md) for the provider-specific parameters and requirements.

