# Todoist: List Projects

Retrieves projects from Todoist.

```
POST https://connect.mindcloud.co/v2/universal/apps/todoist/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Todoist `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/todoist/actions/list-projects/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/todoist/actions/list-projects/run', {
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
| `limit` | number | no | Maximum number of projects to return. |
| `cursor` | string | no | Pagination cursor returned from previous list response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canAssignTasks": true,
      "childOrder": 1,
      "color": "string",
      "createdAt": "string",
      "description": "string",
      "id": "string",
      "inboxProject": true,
      "isFavorite": true,
      "isShared": true,
      "name": "Ava Chen",
      "parentId": "string",
      "role": "string",
      "updatedAt": "string",
      "viewStyle": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canAssignTasks` | boolean | Whether tasks can be assigned |
| `childOrder` | number | Display order |
| `color` | string | Project color |
| `createdAt` | string | Creation timestamp |
| `description` | string | Project description |
| `id` | string | Project ID |
| `inboxProject` | boolean | Whether this is inbox project |
| `isFavorite` | boolean | Whether project is favorite |
| `isShared` | boolean | Whether project is shared |
| `name` | string | Project name |
| `parentId` | string | Parent project ID |
| `role` | string | User role for project |
| `updatedAt` | string | Update timestamp |
| `viewStyle` | string | Project view style |

## Native endpoint

Through the native Todoist API, this operation is `GET /api/v1/projects` (base URL `https://api.todoist.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

