# Conversion Tools: Delete Task Files Immediately

Permanently deletes a task's files from Conversion Tools.

```
POST https://connect.mindcloud.co/v2/universal/apps/conversionTools/actions/delete-task-files-immediately/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conversion Tools `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conversionTools/actions/delete-task-files-immediately/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "28f2f333593949fe9b33c859c6d339de"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/conversionTools/actions/delete-task-files-immediately/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "28f2f333593949fe9b33c859c6d339de"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | The task ID whose files should be deleted. Example: `28f2f333593949fe9b33c859c6d339de`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Conversion Tools API returns.

## Native endpoint

Through the native Conversion Tools API, this operation is `POST /tasks/:taskId/delete` (base URL `https://api.conversiontools.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-task-files-immediately.md) for the provider-specific parameters and requirements.

