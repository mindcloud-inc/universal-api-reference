# Agent Mail: List Inbox Drafts

Retrieves drafts from a specific AgentMail inbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-inbox-drafts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agent Mail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-inbox-drafts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inboxId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-inbox-drafts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inboxId": "string"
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
| `inboxId` | string | yes | The AgentMail inbox ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "draft_id": "string",
      "inbox_id": "string",
      "labels": [
        "string"
      ],
      "preview": "string",
      "send_at": "2026-05-07T12:00:00.000Z",
      "send_status": "string",
      "subject": "string",
      "to": [
        "string"
      ],
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | array<object> | Draft attachments. |
| `draft_id` | string | ID of the draft. |
| `inbox_id` | string | The ID of the inbox. |
| `labels` | array<string> | Labels on the draft. |
| `preview` | string | Draft text preview. |
| `send_at` | date | Scheduled send timestamp. |
| `send_status` | string | Scheduled send status of the draft. |
| `subject` | string | Draft subject. |
| `to` | array<string> | Draft recipient addresses. |
| `updated_at` | date | Last update timestamp. |

## Native endpoint

Through the native Agent Mail API, this operation is `GET /inboxes/{inbox_id}/drafts` (base URL `https://api.agentmail.to/v0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-inbox-drafts.md) for the provider-specific parameters and requirements.

