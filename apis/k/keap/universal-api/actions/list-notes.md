# Keap: List Notes



```
POST https://connect.mindcloud.co/v2/universal/apps/keap/actions/list-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Keap `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keap/actions/list-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contact_id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keap/actions/list-notes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contact_id": "string"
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
| `contact_id` | string | yes | The unique identifier of the contact. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedToUser": {
        "emailAddress": "ava@example.com",
        "familyName": "Ava Chen",
        "givenName": "Ava Chen",
        "id": "string"
      },
      "contactId": "string",
      "createdByUserId": "string",
      "createTime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "lastUpdatedByUserId": "string",
      "text": "string",
      "type": "string",
      "updateTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedToUser.emailAddress` | string |  |
| `assignedToUser.familyName` | string |  |
| `assignedToUser.givenName` | string |  |
| `assignedToUser.id` | string |  |
| `contactId` | string |  |
| `createdByUserId` | string |  |
| `createTime` | date |  |
| `id` | string |  |
| `lastUpdatedByUserId` | string |  |
| `text` | string |  |
| `type` | string |  |
| `updateTime` | date |  |

## Native endpoint

Through the native Keap API, this operation is `GET /contacts/:contact_id/notes` (base URL `https://api.infusionsoft.com/crm/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-notes.md) for the provider-specific parameters and requirements.

