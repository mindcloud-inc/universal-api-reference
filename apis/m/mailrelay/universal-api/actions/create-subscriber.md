# Mailrelay: Create Subscriber

Creates a new subscriber in Mailrelay.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailrelay/actions/create-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mailrelay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailrelay/actions/create-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "subscriber@example.com",
    "status": "active"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailrelay/actions/create-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "subscriber@example.com",
      "status": "active"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | no | Subscriber country in ISO 3166-1 alpha-2 format. |
| `email` | string | yes | Subscriber email address. Example: `subscriber@example.com`. |
| `groupIds[]` | array<number> | no | Group IDs to assign to the subscriber. Example: `1,4,5`. |
| `locale` | string | no | Subscriber locale. |
| `name` | string | no | Subscriber name. |
| `status` | list | yes | Initial subscriber status. One of: `0`, `1`. Example: `active`. |
| `timeZone` | string | no | Subscriber time zone. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "birthday": "2026-05-07T12:00:00.000Z",
      "bounceCategory": "string",
      "bounced": true,
      "city": "string",
      "country": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customFields": {},
      "email": "ava@example.com",
      "globalBan": true,
      "groups": [
        {}
      ],
      "id": 1,
      "localBan": true,
      "locale": "string",
      "name": "Ava Chen",
      "reportedSpam": true,
      "score": 1,
      "smsPhone": "string",
      "smsStatus": "string",
      "state": "string",
      "status": "string",
      "subscribedAt": "2026-05-07T12:00:00.000Z",
      "subscribedWithAcceptance": true,
      "subscribeIp": "string",
      "timeZone": "string",
      "unsubscribed": true,
      "unsubscribedAt": "2026-05-07T12:00:00.000Z",
      "unsubscribeIp": "string",
      "unsubscribeSentEmailId": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "website": "string",
      "whatsappPhone": "string",
      "whatsappStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `birthday` | date |  |
| `bounceCategory` | string |  |
| `bounced` | boolean |  |
| `city` | string |  |
| `country` | string |  |
| `createdAt` | date |  |
| `customFields` | object |  |
| `email` | string |  |
| `globalBan` | boolean |  |
| `groups` | array<object> |  |
| `id` | number |  |
| `localBan` | boolean |  |
| `locale` | string |  |
| `name` | string |  |
| `reportedSpam` | boolean |  |
| `score` | number |  |
| `smsPhone` | string |  |
| `smsStatus` | string |  |
| `state` | string |  |
| `status` | string |  |
| `subscribedAt` | date |  |
| `subscribedWithAcceptance` | boolean |  |
| `subscribeIp` | string |  |
| `timeZone` | string |  |
| `unsubscribed` | boolean |  |
| `unsubscribedAt` | date |  |
| `unsubscribeIp` | string |  |
| `unsubscribeSentEmailId` | number |  |
| `updatedAt` | date |  |
| `website` | string |  |
| `whatsappPhone` | string |  |
| `whatsappStatus` | string |  |

## Native endpoint

Through the native Mailrelay API, this operation is `POST subscribers` (base URL `https://{{credentials.accountDomain}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-subscriber.md) for the provider-specific parameters and requirements.

