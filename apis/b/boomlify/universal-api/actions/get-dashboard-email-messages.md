# Boomlify: Get Dashboard Email Messages

Retrieves received messages for a dashboard email in Boomlify.

```
POST https://connect.mindcloud.co/v2/universal/apps/boomlify/actions/get-dashboard-email-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Boomlify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boomlify/actions/get-dashboard-email-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boomlify/actions/get-dashboard-email-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
| `id` | string | yes | Boomlify dashboard email UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "from": "ava@example.com",
      "html": "string",
      "id": "string",
      "subject": "string",
      "text": "string",
      "to": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | array<object> | Message attachments. |
| `createdAt` | date | Message receipt timestamp. |
| `from` | string | Sender address. |
| `html` | string | HTML message body. |
| `id` | string | Dashboard message identifier. |
| `subject` | string | Message subject. |
| `text` | string | Plain-text message body. |
| `to` | string | Recipient address. |

## Native endpoint

Through the native Boomlify API, this operation is `GET /api/v1/emails/{id}/messages` (base URL `https://v1.boomlify.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-dashboard-email-messages.md) for the provider-specific parameters and requirements.

