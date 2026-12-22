# BugHerd: Show Attachment

Retrieves an attachment from a BugHerd task.

```
POST https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/show-attachment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BugHerd `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/show-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "taskId": 1,
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/show-attachment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "taskId": 1,
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | The BugHerd project ID. |
| `taskId` | number | yes | The BugHerd task ID. |
| `id` | number | yes | The BugHerd attachment ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "fileName": "Ava Chen",
      "id": 1,
      "taskId": 1,
      "url": "https://example.com",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | When the attachment was created. |
| `fileName` | string | The attachment file name, when present. |
| `id` | number | The BugHerd attachment ID. |
| `taskId` | number | The BugHerd task ID that owns the attachment. |
| `url` | string | The attachment URL. |
| `userId` | number | The BugHerd user ID, when present. |

## Native endpoint

Through the native BugHerd API, this operation is `GET projects/:project_id/tasks/:task_id/attachments/:id.json` (base URL `https://www.bugherd.com/api_v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/show-attachment.md) for the provider-specific parameters and requirements.

