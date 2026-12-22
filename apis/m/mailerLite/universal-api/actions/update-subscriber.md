# MailerLite: Update Subscriber

Updates an existing subscriber in MailerLite.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/update-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerLite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/update-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "180863157267334516"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/update-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "180863157267334516"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Subscriber ID for the account. Example: `180863157267334516`. |
| `fields` | object | no | Field values keyed by default or custom field name. Example: `[object Object]`. |
| `groups[]` | array<string> | no | Existing group IDs to keep on the subscriber. Example: `123`. |
| `status` | string | no | Subscriber status. Example: `active`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscribedAt` | string | no | Subscription timestamp in yyyy-MM-dd HH:mm:ss format. Example: `2026-03-05 12:00:00`. |
| `ipAddress` | string | no | Subscriber IP address. Example: `203.0.113.10`. |
| `optedInAt` | string | no | Opt-in timestamp in yyyy-MM-dd HH:mm:ss format. Example: `2026-03-05 12:00:00`. |
| `optinIp` | string | no | Opt-in IP address. Example: `203.0.113.10`. |
| `unsubscribedAt` | string | no | Unsubscribe timestamp in yyyy-MM-dd HH:mm:ss format. Example: `2026-03-05 12:00:00`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clickRate": 1,
      "clicksCount": 1,
      "createdAt": "string",
      "email": "ava@example.com",
      "fields": {},
      "groups": [
        {}
      ],
      "id": "string",
      "ipAddress": "string",
      "location": {},
      "openRate": 1,
      "opensCount": 1,
      "optedInAt": "string",
      "optinIp": "string",
      "sent": 1,
      "source": "string",
      "status": "string",
      "subscribedAt": "string",
      "unsubscribedAt": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clickRate` | number | Click rate percentage. |
| `clicksCount` | number | Email click count. |
| `createdAt` | string | Record creation timestamp. |
| `email` | string | Subscriber email address. |
| `fields` | object | Subscriber field values keyed by field name. |
| `groups` | array<object> | Groups attached to the subscriber. |
| `id` | string | MailerLite subscriber ID. |
| `ipAddress` | string | Subscriber IP address. |
| `location` | object | Resolved subscriber location data when available. |
| `openRate` | number | Open rate percentage. |
| `opensCount` | number | Email open count. |
| `optedInAt` | string | Opt-in timestamp. |
| `optinIp` | string | Opt-in IP address. |
| `sent` | number | Sent campaign count. |
| `source` | string | Subscriber source. |
| `status` | string | Subscriber status. |
| `subscribedAt` | string | Subscription timestamp. |
| `unsubscribedAt` | string | Unsubscribe timestamp. |
| `updatedAt` | string | Record update timestamp. |

## Native endpoint

Through the native MailerLite API, this operation is `PUT /subscribers/:id` (base URL `https://connect.mailerlite.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-subscriber.md) for the provider-specific parameters and requirements.

