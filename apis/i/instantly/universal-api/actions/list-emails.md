# Instantly: List Emails

Retrieves emails from Instantly.

```
POST https://connect.mindcloud.co/v2/universal/apps/instantly/actions/list-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instantly `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantly/actions/list-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantly/actions/list-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "eaccount": "ava@example.com",
      "from_address_email": "ava@example.com",
      "id": "string",
      "is_unread": 1,
      "subject": "string",
      "thread_id": "string",
      "timestamp_created": "2026-05-07T12:00:00.000Z",
      "to_address_email_list": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `eaccount` | string | Sending email account. |
| `from_address_email` | string | Sender email address. |
| `id` | string | Email UUID. |
| `is_unread` | number | Unread flag. |
| `subject` | string | Email subject. |
| `thread_id` | string | Email thread ID. |
| `timestamp_created` | date | Timestamp when the email was created. |
| `to_address_email_list` | string | Recipient email list. |

## Native endpoint

Through the native Instantly API, this operation is `GET /api/v2/emails` (base URL `https://api.instantly.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-emails.md) for the provider-specific parameters and requirements.

