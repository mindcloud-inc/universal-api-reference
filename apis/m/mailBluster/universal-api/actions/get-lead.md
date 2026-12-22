# MailBluster: Get Lead

Retrieves a lead from MailBluster by lead hash.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailBluster/actions/get-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailBluster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailBluster/actions/get-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadHash": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailBluster/actions/get-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadHash": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadHash` | string | yes | MD5 hash of the lead email. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "email": "ava@example.com",
      "fields": {},
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": 1,
      "ipAddress": "string",
      "lastName": "Chen",
      "meta": {},
      "optInStatus": "string",
      "subscribed": true,
      "tags": [
        "string"
      ],
      "timezone": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Creation timestamp. |
| `email` | string | Lead email address. |
| `fields` | object | Custom field values. |
| `firstName` | string | Lead first name. |
| `fullName` | string | Lead full name. |
| `id` | number | MailBluster lead ID. |
| `ipAddress` | string | Lead IP address when available. |
| `lastName` | string | Lead last name. |
| `meta` | object | Lead metadata. |
| `optInStatus` | string | Opt-in status. |
| `subscribed` | boolean | Whether the lead is subscribed. |
| `tags` | array<string> | Lead tags. |
| `timezone` | string | Lead timezone when available. |
| `updatedAt` | string | Last update timestamp. |

## Native endpoint

Through the native MailBluster API, this operation is `GET /leads/:leadHash` (base URL `https://api.mailbluster.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lead.md) for the provider-specific parameters and requirements.

