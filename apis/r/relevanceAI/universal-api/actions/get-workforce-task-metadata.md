# Relevance AI: Get Workforce Task Metadata



```
POST https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/get-workforce-task-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Relevance AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/get-workforce-task-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/get-workforce-task-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | The workforce task id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "metadata": {
        "chat_mode": "string",
        "insert_date": "2026-05-07T12:00:00.000Z",
        "project": "string",
        "requested_state": "string",
        "state": "string",
        "task_type": "string",
        "title": "string",
        "update_date": "2026-05-07T12:00:00.000Z",
        "workforce_id": "string",
        "workforce_task_id": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metadata.chat_mode` | string | The workforce chat mode. |
| `metadata.insert_date` | date | When the task was created. |
| `metadata.project` | string | The Relevance AI project ID. |
| `metadata.requested_state` | string | The requested state for the task. |
| `metadata.state` | string | The current task state. |
| `metadata.task_type` | string | The workforce task type. |
| `metadata.title` | string | The workforce task title. |
| `metadata.update_date` | date | When the task was last updated. |
| `metadata.workforce_id` | string | The workforce ID. |
| `metadata.workforce_task_id` | string | The workforce task ID. |

## Native endpoint

Through the native Relevance AI API, this operation is `GET /workforce/tasks/:taskId/metadata` (base URL `https://api-{{credentials.region}}.stack.tryrelevance.com/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workforce-task-metadata.md) for the provider-specific parameters and requirements.

