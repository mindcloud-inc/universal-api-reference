# Kanban Tool: List Board Changelogs



```
POST https://connect.mindcloud.co/v2/universal/apps/kanbanTool/actions/list-board-changelogs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kanban Tool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanTool/actions/list-board-changelogs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "boardId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kanbanTool/actions/list-board-changelogs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "boardId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `boardId` | number | yes | Kanban Tool board ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `before` | number | no | Only return changelogs with an ID smaller than this value. Example: `500000`. |
| `after` | number | no | Only return changelogs with an ID greater than this value. Example: `500000`. |
| `limit` | number | no | Maximum number of changelog entries to return. Example: `50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "board_id": 1,
      "changed_object_type": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": 1,
      "what": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `board_id` | number |  |
| `changed_object_type` | string |  |
| `created_at` | date |  |
| `description` | string |  |
| `id` | number |  |
| `what` | string |  |

## Native endpoint

Through the native Kanban Tool API, this operation is `GET /boards/:board_id/changelog.json` (base URL `https://{{credentials.domain}}.kanbantool.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-board-changelogs.md) for the provider-specific parameters and requirements.

