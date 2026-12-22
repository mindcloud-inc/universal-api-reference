# smsmode: List SMS Campaigns



```
POST https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/list-sms-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smsmode `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/list-sms-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/list-sms-campaigns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string"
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
      "endDate": "2026-05-07T12:00:00.000Z",
      "from": "string",
      "href": "string",
      "price": {
        "amount": 1,
        "currency": "string"
      },
      "quantity": 1,
      "recipients": [
        {
          "refClient": "string",
          "to": "string"
        }
      ],
      "refClient": "string",
      "sentDate": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "statuses": [
        {
          "quantity": 1,
          "value": "string"
        }
      ],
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
| `endDate` | date |  |
| `from` | string |  |
| `href` | string |  |
| `price.amount` | number |  |
| `price.currency` | string |  |
| `quantity` | number |  |
| `recipients[].refClient` | string |  |
| `recipients[].to` | string |  |
| `refClient` | string |  |
| `sentDate` | date |  |
| `status` | string |  |
| `statuses[].quantity` | number |  |
| `statuses[].value` | string |  |
| `type` | string |  |

## Native endpoint

Through the native smsmode API, this operation is `GET sms/v1/channels/:channelId/campaigns` (base URL `https://rest.smsmode.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sms-campaigns.md) for the provider-specific parameters and requirements.

