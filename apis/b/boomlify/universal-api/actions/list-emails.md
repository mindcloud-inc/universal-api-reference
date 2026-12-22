# Boomlify: List Emails

Retrieves active temporary emails from Boomlify.

```
POST https://connect.mindcloud.co/v2/universal/apps/boomlify/actions/list-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Boomlify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boomlify/actions/list-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boomlify/actions/list-emails/run', {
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
| `includeExpired` | boolean | no | Whether expired emails should be included. |
| `permanentOnly` | boolean | no | Whether to return only permanent emails. |
| `includePermanent` | boolean | no | Whether permanent emails should be included. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "ava@example.com",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "domain": "string",
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isCustomDomain": true,
      "isExpired": true,
      "messageCount": 1,
      "source": "string",
      "timeRemaining": {
        "minutes": 1,
        "seconds": 1,
        "totalMs": 1
      },
      "timeTier": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Temporary email address. |
| `createdAt` | date | Creation timestamp. |
| `domain` | string | Email domain. |
| `expiresAt` | date | Expiration timestamp. |
| `id` | string | Email identifier. |
| `isCustomDomain` | boolean | Whether the address uses a custom domain. |
| `isExpired` | boolean | Whether the address is expired. |
| `messageCount` | number | Number of received messages. |
| `source` | string | Creation source. |
| `timeRemaining` | object | Remaining lifetime details. |
| `timeRemaining.minutes` | number | Remaining whole minutes. |
| `timeRemaining.seconds` | number | Remaining seconds. |
| `timeRemaining.totalMs` | number | Remaining lifetime in milliseconds. |
| `timeTier` | string | Email duration tier. |

## Native endpoint

Through the native Boomlify API, this operation is `GET /api/v1/emails` (base URL `https://v1.boomlify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-emails.md) for the provider-specific parameters and requirements.

