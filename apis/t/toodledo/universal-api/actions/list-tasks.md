# Toodledo: List Tasks

Retrieves tasks from Toodledo.

```
POST https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toodledo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-tasks/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `before` | number | no | Return only tasks modified before this GMT Unix timestamp. |
| `after` | number | no | Return only tasks modified after this GMT Unix timestamp. |
| `comp` | number | no | Use 0 for uncompleted only, 1 for completed only, or -1 for both. |
| `id` | number | no | Fetch a single task by its numeric Toodledo task ID. |
| `start` | number | no | Number of records to skip before returning results. |
| `num` | number | no | Maximum number of tasks to return. Toodledo documents a default and max of 1000. |
| `fields` | string | no | Comma-separated optional task fields to include in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completed": 1,
      "folder": 1,
      "id": 1,
      "modified": 1,
      "priority": 1,
      "star": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed` | number | Completion timestamp or 0. |
| `folder` | number | Folder ID. |
| `id` | number | Task ID. |
| `modified` | number | Last modification timestamp. |
| `priority` | number | Priority value. |
| `star` | number | Starred flag. |
| `title` | string | Task title. |

## Native endpoint

Through the native Toodledo API, this operation is `GET /tasks/get.php` (base URL `https://api.toodledo.com/3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

