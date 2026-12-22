# KanbanFlow: Get board

Retrieves the structure of a KanbanFlow board.

```
POST https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-board/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KanbanFlow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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



## Response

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

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `colors` | array<object> |  |
| `colors[].name` | string |  |
| `colors[].value` | string |  |
| `columns` | array<object> |  |
| `columns[].name` | string |  |
| `columns[].uniqueId` | string |  |
| `name` | string |  |

## Native endpoint

Through the native KanbanFlow API, this operation is `GET /board` (base URL `https://kanbanflow.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-board.md) for the provider-specific parameters and requirements.

