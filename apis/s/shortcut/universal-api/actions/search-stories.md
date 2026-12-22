# Shortcut: Search Stories



```
POST https://connect.mindcloud.co/v2/universal/apps/shortcut/actions/search-stories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shortcut `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortcut/actions/search-stories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shortcut/actions/search-stories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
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
| `query` | string | yes | The search query to run against stories. |
| `detail` | string | no | The level of detail to return for matched stories. |
| `entityTypes` | list<string> | no | Limit the search to specific entity types. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "completed": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "entityType": "string",
      "epicId": 1,
      "estimate": 1,
      "groupId": "string",
      "id": 1,
      "iterationId": 1,
      "movedAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "projectId": 1,
      "requestedById": "string",
      "started": true,
      "storyType": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workflowStateId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `completed` | boolean |  |
| `createdAt` | date |  |
| `description` | string |  |
| `entityType` | string |  |
| `epicId` | number |  |
| `estimate` | number |  |
| `groupId` | string |  |
| `id` | number |  |
| `iterationId` | number |  |
| `movedAt` | date |  |
| `name` | string |  |
| `projectId` | number |  |
| `requestedById` | string |  |
| `started` | boolean |  |
| `storyType` | string |  |
| `updatedAt` | date |  |
| `workflowStateId` | number |  |

## Native endpoint

Through the native Shortcut API, this operation is `GET /search/stories` (base URL `https://api.app.shortcut.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-stories.md) for the provider-specific parameters and requirements.

