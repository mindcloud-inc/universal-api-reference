# KiteSuite: Move Task To List

Moves a task to another list in KiteSuite.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuite/actions/move-task-to-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KiteSuite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuite/actions/move-task-to-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "newListID": "string",
    "position": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuite/actions/move-task-to-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "newListID": "string",
      "position": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Task ID. |
| `newListID` | string | yes | Destination list ID. |
| `position` | string | yes | Target position in the destination list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "listID": {},
      "priority": "string",
      "projectID": {},
      "summary": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `listID` | object |  |
| `priority` | string |  |
| `projectID` | object |  |
| `summary` | string |  |

## Native endpoint

Through the native KiteSuite API, this operation is `PATCH /api/v1/list/task/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/move-task-to-list.md) for the provider-specific parameters and requirements.

