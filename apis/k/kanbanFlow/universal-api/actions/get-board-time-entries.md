# KanbanFlow: Get board time entries

Retrieves board time entries from KanbanFlow for a time period.

```
POST https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-board-time-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KanbanFlow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-board-time-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-board-time-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Include time entries that start or end after this UTC timestamp. |
| `to` | string | no | Include time entries that start or end before this UTC timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "endTimestamp": "string",
      "entryId": "string",
      "startTimestamp": "string",
      "taskId": "string",
      "type": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string |  |
| `endTimestamp` | string |  |
| `entryId` | string |  |
| `startTimestamp` | string |  |
| `taskId` | string |  |
| `type` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native KanbanFlow API, this operation is `GET /time-entries` (base URL `https://kanbanflow.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-board-time-entries.md) for the provider-specific parameters and requirements.

