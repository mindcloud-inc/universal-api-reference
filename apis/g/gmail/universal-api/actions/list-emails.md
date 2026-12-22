# Google Mail: List Emails

Retrieves messages from a Gmail mailbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/gmail/actions/list-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Mail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gmail/actions/list-emails/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gmail/actions/list-emails/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | no | Search threads matching a query. Supports the same query format as the Gmail search box. For example: "from:myusername@example.com is:unread". |
| `labelIds` | list<string> | no | Only return messages with labels that match all of the specified label IDs. Messages in a thread might have labels that other messages in the same thread don't have. |
| `receivedAfter` | date | no | Filters emails to only include those received after a specified date and time |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "threadId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `threadId` | string |  |

## Native endpoint

Through the native Google Mail API, this operation is `GET /messages` (base URL `https://gmail.googleapis.com/gmail/v1/users/:userId`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-emails.md) for the provider-specific parameters and requirements.

