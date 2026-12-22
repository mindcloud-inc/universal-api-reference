# Parsio: Get Mailbox



```
POST https://connect.mindcloud.co/v2/universal/apps/parsio/actions/get-mailbox/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parsio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parsio/actions/get-mailbox/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mailboxId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parsio/actions/get-mailbox/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mailboxId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mailboxId` | string | yes | Parsio mailbox ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "collectEmails": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "emailPrefix": "ava@example.com",
      "isActive": true,
      "name": "Ava Chen",
      "processAttachments": true,
      "stats": {
        "docsFailed": 1,
        "docsParsed": 1,
        "docsTotal": 1
      },
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `collectEmails` | boolean | Whether the mailbox collects email addresses. |
| `createdAt` | date | Mailbox creation timestamp. |
| `emailPrefix` | string | Mailbox email prefix. |
| `isActive` | boolean | Whether the mailbox is active. |
| `name` | string | Mailbox name. |
| `processAttachments` | boolean | Whether email attachments are processed. |
| `stats.docsFailed` | number | Total failed documents. |
| `stats.docsParsed` | number | Total parsed documents. |
| `stats.docsTotal` | number | Total documents received. |
| `status` | string | Mailbox status. |
| `updatedAt` | date | Mailbox update timestamp. |

## Native endpoint

Through the native Parsio API, this operation is `GET /mailboxes/:mailbox_id` (base URL `https://api.parsio.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-mailbox.md) for the provider-specific parameters and requirements.

