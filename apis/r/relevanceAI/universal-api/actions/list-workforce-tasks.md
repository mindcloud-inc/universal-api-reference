# Relevance AI: List Workforce Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/list-workforce-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Relevance AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/list-workforce-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workforceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/list-workforce-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workforceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workforceId` | string | yes | The workforce id to list tasks for. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chat_mode` | string | The workforce chat mode. |
| `insert_date` | date | When the task was created. |
| `project` | string | The Relevance AI project ID. |
| `requested_state` | string | The requested state for the task. |
| `state` | string | The current task state. |
| `task_type` | string | The workforce task type. |
| `title` | string | The workforce task title. |
| `update_date` | date | When the task was last updated. |
| `workforce_id` | string | The workforce ID. |
| `workforce_task_id` | string | The workforce task ID. |

## Native endpoint

Through the native Relevance AI API, this operation is `POST /workforce/tasks/list` (base URL `https://api-{{credentials.region}}.stack.tryrelevance.com/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workforce-tasks.md) for the provider-specific parameters and requirements.

