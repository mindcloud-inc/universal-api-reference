# Salesflare: List Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/salesflare/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesflare `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesflare/actions/list-tasks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesflare/actions/list-tasks/run', {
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
| `limit` | number | no | Maximum number of tasks to return. |
| `orderBy` | string | no | Sort expression such as due_date desc. |
| `search` | string | no | Free-text search across tasks. |
| `offset` | number | no | Number of tasks to skip before returning results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": {},
      "assignees": [
        {}
      ],
      "completed": true,
      "creationDate": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": 1,
      "modificationDate": "2026-05-07T12:00:00.000Z",
      "reminderDate": "2026-05-07T12:00:00.000Z",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | object |  |
| `assignees` | array<object> |  |
| `completed` | boolean |  |
| `creationDate` | date |  |
| `description` | string |  |
| `id` | number |  |
| `modificationDate` | date |  |
| `reminderDate` | date |  |
| `type` | string |  |

## Native endpoint

Through the native Salesflare API, this operation is `GET tasks` (base URL `https://api.salesflare.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

