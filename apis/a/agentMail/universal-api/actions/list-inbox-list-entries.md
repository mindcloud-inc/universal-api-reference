# Agent Mail: List Inbox List Entries

Retrieves inbox list entries from a specific AgentMail inbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-inbox-list-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agent Mail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-inbox-list-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "direction": "string",
    "inboxId": "string",
    "type": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-inbox-list-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "direction": "string",
      "inboxId": "string",
      "type": "string"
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
| `direction` | string | yes | List direction: send, receive, or reply. |
| `inboxId` | string | yes | The AgentMail inbox ID. |
| `type` | string | yes | List type: allow or block. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "direction": "string",
      "entry": "ava@example.com",
      "entry_type": "string",
      "inbox_id": "string",
      "list_type": "string",
      "organization_id": "string",
      "pod_id": "string",
      "reason": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | Creation timestamp. |
| `direction` | string | Direction of the list entry. |
| `entry` | string | Email address or domain for the list entry. |
| `entry_type` | string | Email or domain entry type. |
| `inbox_id` | string | ID of the inbox. |
| `list_type` | string | Allow or block list type. |
| `organization_id` | string | ID of the organization. |
| `pod_id` | string | ID of the pod. |
| `reason` | string | Reason for the entry. |

## Native endpoint

Through the native Agent Mail API, this operation is `GET /inboxes/{inbox_id}/lists/{direction}/{type}` (base URL `https://api.agentmail.to/v0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-inbox-list-entries.md) for the provider-specific parameters and requirements.

