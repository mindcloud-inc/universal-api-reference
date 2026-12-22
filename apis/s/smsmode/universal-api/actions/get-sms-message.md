# smsmode: Get SMS Message



```
POST https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-sms-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smsmode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-sms-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "campaignId": "string",
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-sms-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "campaignId": "string",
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
| `channelId` | string | yes | Channel ID path parameter from the smsmode API route. |
| `campaignId` | string | yes | Campaign ID path parameter from the smsmode API route. |
| `messageId` | string | yes | Message ID path parameter from the smsmode API route. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptedAt": "2026-05-07T12:00:00.000Z",
      "body": {
        "encoding": "string",
        "length": 1,
        "messagePartCount": 1,
        "stop": true,
        "text": "string"
      },
      "callbackUrlMo": "https://example.com",
      "callbackUrlStatus": "https://example.com",
      "campaignId": "string",
      "channel": {
        "channelId": "string",
        "flow": "string",
        "name": "Ava Chen",
        "type": "string"
      },
      "direction": "string",
      "from": "string",
      "href": "string",
      "messageId": "string",
      "originMessageId": "string",
      "price": {
        "amount": 1,
        "currency": "string"
      },
      "recipient": {
        "to": "string"
      },
      "refClient": "string",
      "sentDate": "2026-05-07T12:00:00.000Z",
      "status": {
        "deliveryDate": "2026-05-07T12:00:00.000Z",
        "detail": "string",
        "lookup": {
          "country": "string",
          "countryPrefix": "string",
          "isoCountryCode": "string",
          "mcc": "string",
          "mccMnc": "string",
          "mnc": "string",
          "network": "string"
        },
        "value": "string"
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptedAt` | date |  |
| `body.encoding` | string |  |
| `body.length` | number |  |
| `body.messagePartCount` | number |  |
| `body.stop` | boolean |  |
| `body.text` | string |  |
| `callbackUrlMo` | string |  |
| `callbackUrlStatus` | string |  |
| `campaignId` | string |  |
| `channel.channelId` | string |  |
| `channel.flow` | string |  |
| `channel.name` | string |  |
| `channel.type` | string |  |
| `direction` | string |  |
| `from` | string |  |
| `href` | string |  |
| `messageId` | string |  |
| `originMessageId` | string |  |
| `price.amount` | number |  |
| `price.currency` | string |  |
| `recipient.to` | string |  |
| `refClient` | string |  |
| `sentDate` | date |  |
| `status.deliveryDate` | date |  |
| `status.detail` | string |  |
| `status.lookup.country` | string |  |
| `status.lookup.countryPrefix` | string |  |
| `status.lookup.isoCountryCode` | string |  |
| `status.lookup.mcc` | string |  |
| `status.lookup.mccMnc` | string |  |
| `status.lookup.mnc` | string |  |
| `status.lookup.network` | string |  |
| `status.value` | string |  |
| `type` | string |  |

## Native endpoint

Through the native smsmode API, this operation is `GET sms/v1/channels/:channelId/campaigns/:campaignId/messages/:messageId` (base URL `https://rest.smsmode.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sms-message.md) for the provider-specific parameters and requirements.

