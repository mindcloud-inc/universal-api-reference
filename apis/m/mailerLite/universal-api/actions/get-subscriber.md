# MailerLite: Get Subscriber

Retrieves a subscriber from MailerLite by ID or email.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/get-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerLite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/get-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idOrEmail": "dummy@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/get-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idOrEmail": "dummy@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idOrEmail` | string | yes | Subscriber ID or email address to fetch. Example: `dummy@example.com`. |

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

Through the native MailerLite API, this operation is `GET /subscribers/:idOrEmail` (base URL `https://connect.mailerlite.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscriber.md) for the provider-specific parameters and requirements.

