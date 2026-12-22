# KanbanFlow Universal API Examples

These examples use the MindCloud API key and KanbanFlow connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get board

Retrieves the structure of a KanbanFlow board.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-board/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-board/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "colors": [
        {
          "name": "Ava Chen",
          "value": "string"
        }
      ],
      "columns": [
        {
          "name": "Ava Chen",
          "uniqueId": "string"
        }
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get board action reference](actions/get-board.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/kanbanFlow/latest/actions/get-board).

## Add comment

Creates a new comment on a KanbanFlow task.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/add-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string",
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/add-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string",
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "taskCommentId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add comment action reference](actions/add-comment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/kanbanFlow/latest/actions/add-comment).
