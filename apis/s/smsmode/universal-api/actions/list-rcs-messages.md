# smsmode: List RCS Messages



```
POST https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/list-rcs-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smsmode `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/list-rcs-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "campaignId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/list-rcs-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "campaignId": "string"
    },
    limit: 25,
    offset: 0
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptedAt": "2026-05-07T12:00:00.000Z",
      "body": {
        "type": "string"
      },
      "callbackUrlMo": "https://example.com",
      "callbackUrlStatus": "https://example.com",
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
        "value": "string"
      },
      "type": "string",
      "validity": {
        "amount": 1,
        "timeUnit": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptedAt` | date |  |
| `body.type` | string |  |
| `callbackUrlMo` | string |  |
| `callbackUrlStatus` | string |  |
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
| `status.value` | string |  |
| `type` | string |  |
| `validity.amount` | number |  |
| `validity.timeUnit` | string |  |

## Native endpoint

Through the native smsmode API, this operation is `GET rcs/v1/channels/:channelId/campaigns/:campaignId/messages` (base URL `https://rest.smsmode.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-rcs-messages.md) for the provider-specific parameters and requirements.

