# Infobip: Get Inbound SMS Messages



```
POST https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-inbound-sms-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infobip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-inbound-sms-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-inbound-sms-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of messages to be returned in a response. If not set, the latest 50 records are returned. Maximum limit value is `1000` and you can only access messages for the last 48h. |
| `applicationId` | string | no | Application id that the message is linked to. For more details, see our [documentation](https://www.infobip.com/docs/cpaas-x/application-and-entity-management). |
| `entityId` | string | no | Entity id that the message is linked to. For more details, see our [documentation](https://www.infobip.com/docs/cpaas-x/application-and-entity-management). |
| `campaignReferenceId` | string | no | ID of a campaign that was sent in the message. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "messageCount": 1,
      "pendingMessageCount": 1,
      "results": {
        "applicationId": "string",
        "callbackData": "string",
        "campaignReferenceId": "string",
        "cleanText": "string",
        "entityId": "string",
        "from": "string",
        "keyword": "string",
        "messageId": "string",
        "price": {
          "currency": "string",
          "pricePerMessage": 1
        },
        "receivedAt": "2026-05-07T12:00:00.000Z",
        "smsCount": 1,
        "text": "string",
        "to": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `messageCount` | number |  |
| `pendingMessageCount` | number |  |
| `results` | array<object> |  |
| `results.applicationId` | string |  |
| `results.callbackData` | string |  |
| `results.campaignReferenceId` | string |  |
| `results.cleanText` | string |  |
| `results.entityId` | string |  |
| `results.from` | string |  |
| `results.keyword` | string |  |
| `results.messageId` | string |  |
| `results.price` | object |  |
| `results.price.currency` | string |  |
| `results.price.pricePerMessage` | number |  |
| `results.receivedAt` | date |  |
| `results.smsCount` | number |  |
| `results.text` | string |  |
| `results.to` | string |  |

## Native endpoint

Through the native Infobip API, this operation is `GET /sms/1/inbox/reports` (base URL `https://rkpzwe.api.infobip.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inbound-sms-messages.md) for the provider-specific parameters and requirements.

