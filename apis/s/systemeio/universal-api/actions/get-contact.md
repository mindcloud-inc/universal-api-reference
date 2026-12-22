# Systeme.io: Get Contact

Retrieves a contact resource from Systeme.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/systemeio/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Systeme.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/systemeio/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/systemeio/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Contact identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bounced": true,
      "email": "ava@example.com",
      "fields": [
        {}
      ],
      "id": 1,
      "locale": "string",
      "needsConfirmation": true,
      "registeredAt": "2026-05-07T12:00:00.000Z",
      "sourceURL": "https://example.com",
      "tags": [
        {}
      ],
      "unsubscribed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounced` | boolean | Bounced state. |
| `email` | string | Contact email. |
| `fields` | array<object> | Contact custom fields. |
| `id` | number | Contact ID. |
| `locale` | string | Contact locale. |
| `needsConfirmation` | boolean | Needs confirmation state. |
| `registeredAt` | date | Contact registration timestamp. |
| `sourceURL` | string | Contact source URL if present. |
| `tags` | array<object> | Assigned tags. |
| `unsubscribed` | boolean | Unsubscribed state. |

## Native endpoint

Through the native Systeme.io API, this operation is `GET /api/contacts/:id` (base URL `https://api.systeme.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

