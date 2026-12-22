# zipBoard: Delete Project

Deletes an existing project from zipBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/delete-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a zipBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/delete-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/delete-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Project record ID to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "isEnabled": true,
      "orgId": "string",
      "projectId": "string",
      "screenCount": 1,
      "taskCount": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Project description. |
| `id` | string | Project identifier. |
| `isEnabled` | boolean | Whether the project is enabled. |
| `orgId` | string | Organization identifier. |
| `projectId` | string | Project code. |
| `screenCount` | number | Screen count. |
| `taskCount` | number | Task count. |
| `title` | string | Project title. |

## Native endpoint

Through the native zipBoard API, this operation is `DELETE /projects/:id` (base URL `https://app.zipboard.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-project.md) for the provider-specific parameters and requirements.

