# Instantly: Update Email

Updates an existing email in Instantly.

```
POST https://connect.mindcloud.co/v2/universal/apps/instantly/actions/update-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instantly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantly/actions/update-email/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantly/actions/update-email/run', {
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
| `id` | string | yes | Email UUID. |
| `isUnread` | number | no | Unread flag. |
| `reminderTs` | date | no | Reminder timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "is_unread": 1,
      "reminder_ts": "2026-05-07T12:00:00.000Z",
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Email ID. |
| `is_unread` | number | Unread flag. |
| `reminder_ts` | date | Reminder timestamp. |
| `subject` | string | Subject. |

## Native endpoint

Through the native Instantly API, this operation is `PATCH /api/v2/emails/:id` (base URL `https://api.instantly.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-email.md) for the provider-specific parameters and requirements.

