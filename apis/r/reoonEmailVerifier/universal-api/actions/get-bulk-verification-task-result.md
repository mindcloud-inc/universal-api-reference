# Reoon Email Verifier: Get Bulk Verification Task Result



```
POST https://connect.mindcloud.co/v2/universal/apps/reoonEmailVerifier/actions/get-bulk-verification-task-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reoon Email Verifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reoonEmailVerifier/actions/get-bulk-verification-task-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reoonEmailVerifier/actions/get-bulk-verification-task-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `taskId` | number | yes | The bulk verification task id returned by Reoon. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count_checked": 1,
      "count_total": 1,
      "name": "Ava Chen",
      "progress_percentage": 1,
      "results": {},
      "status": "string",
      "task_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count_checked` | number |  |
| `count_total` | number |  |
| `name` | string |  |
| `progress_percentage` | number |  |
| `results` | object |  |
| `status` | string |  |
| `task_id` | string |  |

## Native endpoint

Through the native Reoon Email Verifier API, this operation is `GET /get-result-bulk-verification-task/` (base URL `https://emailverifier.reoon.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-verification-task-result.md) for the provider-specific parameters and requirements.

