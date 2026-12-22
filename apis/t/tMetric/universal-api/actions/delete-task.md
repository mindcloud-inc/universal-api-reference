# TMetric: Delete Task



```
POST https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/delete-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TMetric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/delete-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "taskId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/delete-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "taskId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | Workspace identifier. |
| `taskId` | number | yes | Task identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string",
      "meta": {
        "curl": "https://example.com",
        "response": {
          "status": 1,
          "statusText": "string"
        }
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string |  |
| `meta.curl` | string |  |
| `meta.response.status` | number |  |
| `meta.response.statusText` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native TMetric API, this operation is `DELETE /accounts/:accountId/tasks/:taskId` (base URL `https://app.tmetric.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-task.md) for the provider-specific parameters and requirements.

