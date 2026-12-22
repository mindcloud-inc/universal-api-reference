# Sender: List Subscriber Events



```
POST https://connect.mindcloud.co/v2/universal/apps/sender/actions/list-subscriber-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sender/actions/list-subscriber-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriberKey": "user@example.com",
    "actions": "See notes for format"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sender/actions/list-subscriber-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriberKey": "user@example.com",
      "actions": "See notes for format"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriberKey` | string | yes | Subscriber email address, phone number, or ID. Example: `user@example.com`. |
| `actions` | string<string> | yes | JSON array string of one or more event action types: opened, bounced, clicked, unsubscribed, or got. Example: `See notes for format`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customEvents": [
        "string"
      ],
      "email": {
        "channelStatus": [
          "ava@example.com"
        ],
        "got": [
          "ava@example.com"
        ]
      },
      "emailCampaign": {
        "bounced": 1,
        "clickedCount": 1,
        "openedCount": 1,
        "sentCount": 1,
        "spamReported": 1,
        "unsubscribed": 1
      },
      "siteVisits": [
        "string"
      ],
      "sms": {
        "channelStatus": [
          "string"
        ]
      },
      "smsCampaign": {
        "clickedCount": 1,
        "deliveredCount": 1,
        "failedCount": 1,
        "sentCount": 1,
        "unsubscribed": 1
      },
      "store": [
        "string"
      ],
      "subscriberChanges": [
        "string"
      ],
      "temail": {
        "channelStatus": [
          "ava@example.com"
        ],
        "got": [
          "ava@example.com"
        ]
      },
      "tsms": {
        "channelStatus": [
          "string"
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customEvents` | array |  |
| `email.channelStatus` | array |  |
| `email.got` | array |  |
| `emailCampaign.bounced` | number |  |
| `emailCampaign.clickedCount` | number |  |
| `emailCampaign.openedCount` | number |  |
| `emailCampaign.sentCount` | number |  |
| `emailCampaign.spamReported` | number |  |
| `emailCampaign.unsubscribed` | number |  |
| `siteVisits` | array |  |
| `sms.channelStatus` | array |  |
| `smsCampaign.clickedCount` | number |  |
| `smsCampaign.deliveredCount` | number |  |
| `smsCampaign.failedCount` | number |  |
| `smsCampaign.sentCount` | number |  |
| `smsCampaign.unsubscribed` | number |  |
| `store` | array |  |
| `subscriberChanges` | array |  |
| `temail.channelStatus` | array |  |
| `temail.got` | array |  |
| `tsms.channelStatus` | array |  |

## Native endpoint

Through the native Sender API, this operation is `GET /subscribers/:subscriberKey/events` (base URL `https://api.sender.net/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscriber-events.md) for the provider-specific parameters and requirements.

