# MailerSend: Get Domain



```
POST https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domainId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domainId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainId` | string | yes | ID of the MailerSend domain. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "dkim": true,
      "domainSettings": {},
      "domainStats": {},
      "hasNotQueuedMessages": true,
      "id": "string",
      "isCnameActive": true,
      "isCnameVerified": true,
      "isDnsActive": true,
      "isTrackingAllowed": true,
      "isVerified": true,
      "name": "Ava Chen",
      "notQueuedMessagesCount": 1,
      "spf": true,
      "totals": [
        {}
      ],
      "tracking": true,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `dkim` | boolean |  |
| `domainSettings` | object |  |
| `domainStats` | object |  |
| `hasNotQueuedMessages` | boolean |  |
| `id` | string |  |
| `isCnameActive` | boolean |  |
| `isCnameVerified` | boolean |  |
| `isDnsActive` | boolean |  |
| `isTrackingAllowed` | boolean |  |
| `isVerified` | boolean |  |
| `name` | string |  |
| `notQueuedMessagesCount` | number |  |
| `spf` | boolean |  |
| `totals` | array<object> |  |
| `tracking` | boolean |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native MailerSend API, this operation is `GET /domains/:domain_id` (base URL `https://api.mailersend.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain.md) for the provider-specific parameters and requirements.

