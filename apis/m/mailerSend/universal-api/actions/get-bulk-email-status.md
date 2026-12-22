# MailerSend: Get Bulk Email Status



```
POST https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-bulk-email-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-bulk-email-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bulkEmailId": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-bulk-email-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bulkEmailId": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bulkEmailId` | string | yes | ID of the MailerSend bulk email job. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "id": "string",
      "messagesId": "string",
      "state": "string",
      "suppressedRecipients": [
        {}
      ],
      "suppressedRecipientsCount": 1,
      "totalRecipientsCount": 1,
      "updatedAt": "string",
      "validationErrors": [
        {}
      ],
      "validationErrorsCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Bulk email job creation timestamp. |
| `id` | string | MailerSend bulk email job ID. |
| `messagesId` | string | Serialized message ID collection returned by MailerSend. |
| `state` | string | Processing state of the bulk email job. |
| `suppressedRecipients` | array<object> | Suppressed recipient records when present. |
| `suppressedRecipientsCount` | number | Number of suppressed recipients. |
| `totalRecipientsCount` | number | Total recipients in the bulk email job. |
| `updatedAt` | string | Bulk email job update timestamp. |
| `validationErrors` | array<object> | Validation error records when present. |
| `validationErrorsCount` | number | Number of validation errors in the bulk email job. |

## Native endpoint

Through the native MailerSend API, this operation is `GET /bulk-email/:bulk_email_id` (base URL `https://api.mailersend.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-email-status.md) for the provider-specific parameters and requirements.

