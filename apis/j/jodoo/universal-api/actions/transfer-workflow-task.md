# Jodoo: Transfer Workflow Task



```
POST https://connect.mindcloud.co/v2/universal/apps/jodoo/actions/transfer-workflow-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jodoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jodoo/actions/transfer-workflow-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "jdy-57q312f65pz7",
    "instanceId": "6358af7c1f4eab0007704076",
    "taskId": "6358af8446f8db00072d6121",
    "transferUsername": "jdy-y69rlimdfquz"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jodoo/actions/transfer-workflow-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "jdy-57q312f65pz7",
      "instanceId": "6358af7c1f4eab0007704076",
      "taskId": "6358af8446f8db00072d6121",
      "transferUsername": "jdy-y69rlimdfquz"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | Username currently assigned to the workflow task. Example: `jdy-57q312f65pz7`. |
| `instanceId` | string | yes | Workflow instance ID, which is the same as the record data ID. Example: `6358af7c1f4eab0007704076`. |
| `taskId` | string | yes | Workflow task ID assigned to the username. Example: `6358af8446f8db00072d6121`. |
| `transferUsername` | string | yes | Username that should receive the task. Example: `jdy-y69rlimdfquz`. |
| `comment` | string | no | Optional transfer comment. Example: `Transferring for follow-up.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `message` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Jodoo API, this operation is `POST https://api.jodoo.com/api/v1/workflow/task/transfer` (base URL `https://api.jodoo.com/api/v5`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/transfer-workflow-task.md) for the provider-specific parameters and requirements.

