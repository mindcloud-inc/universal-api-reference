# Zoho Connect: Get Board Sections

Retrieves board sections from Zoho Connect.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-board-sections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-board-sections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "boardId": "string",
    "scopeID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-board-sections/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "boardId": "string",
      "scopeID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `boardId` | string | yes | ID of the board to return sections for. |
| `scopeID` | string | yes | ID of the network that contains the board. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "boardSections": {
        "board": {
          "desc": "string",
          "id": "string",
          "name": "Ava Chen",
          "status": "string"
        },
        "canEditPartition": true,
        "members": [
          {}
        ],
        "stats": {
          "activeTasks": 1,
          "completedTasks": 1,
          "overdueTasks": 1
        },
        "tags": [
          {}
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `boardSections.board.desc` | string |  |
| `boardSections.board.id` | string |  |
| `boardSections.board.name` | string |  |
| `boardSections.board.status` | string |  |
| `boardSections.canEditPartition` | boolean |  |
| `boardSections.members` | array<object> |  |
| `boardSections.stats.activeTasks` | number |  |
| `boardSections.stats.completedTasks` | number |  |
| `boardSections.stats.overdueTasks` | number |  |
| `boardSections.tags` | array<object> |  |

## Native endpoint

Through the native Zoho Connect API, this operation is `GET /pulse/api/boardSections` (base URL `https://connect.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-board-sections.md) for the provider-specific parameters and requirements.

