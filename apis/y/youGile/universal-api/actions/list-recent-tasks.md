# YouGile: List recent tasks

Retrieves recent tasks from YouGile in reverse order.

```
POST https://connect.mindcloud.co/v2/universal/apps/youGile/actions/list-recent-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YouGile `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youGile/actions/list-recent-tasks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/youGile/actions/list-recent-tasks/run', {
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
| `includeDeleted` | boolean | no | Include deleted tasks in the result. |
| `title` | string | no | Filter tasks by title. |
| `columnId` | string | no | Filter tasks by column ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assignedTo` | string | no | Filter tasks by assignee user ID. |
| `stickerId` | string | no | Filter tasks by sticker ID. |
| `stickerStateId` | string | no | Filter tasks by sticker state ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        {}
      ],
      "paging": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | array<object> |  |
| `paging` | object |  |

## Native endpoint

Through the native YouGile API, this operation is `GET /tasks` (base URL `{{credentials.companyDomain}}/api-v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-recent-tasks.md) for the provider-specific parameters and requirements.

