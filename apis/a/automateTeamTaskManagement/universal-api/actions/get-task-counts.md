# Automate Team - Task Management: Get Task Counts



```
POST https://connect.mindcloud.co/v2/universal/apps/automateTeamTaskManagement/actions/get-task-counts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Automate Team - Task Management `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/automateTeamTaskManagement/actions/get-task-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/automateTeamTaskManagement/actions/get-task-counts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | number | yes | Numeric workspace id, for example 33371. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completed_count": 1,
      "completed_in_time_count": 1,
      "delayed_count": 1,
      "in_progress_count": 1,
      "overdue_count": 1,
      "pending_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed_count` | number |  |
| `completed_in_time_count` | number |  |
| `delayed_count` | number |  |
| `in_progress_count` | number |  |
| `overdue_count` | number |  |
| `pending_count` | number |  |

## Native endpoint

Through the native Automate Team - Task Management API, this operation is `POST /rest/v1/rpc/get_task_counts_v52_cc` (base URL `https://api.automatebusiness.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task-counts.md) for the provider-specific parameters and requirements.

