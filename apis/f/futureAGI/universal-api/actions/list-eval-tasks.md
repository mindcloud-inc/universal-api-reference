# FutureAGI: List Eval Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/futureAGI/actions/list-eval-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FutureAGI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/futureAGI/actions/list-eval-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/futureAGI/actions/list-eval-tasks/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {
        "config": [
          {}
        ],
        "metadata": {
          "totalRows": 1
        },
        "table": [
          {}
        ]
      },
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result.config` | array<object> |  |
| `result.metadata.totalRows` | number |  |
| `result.table` | array<object> |  |
| `status` | boolean |  |

## Native endpoint

Through the native FutureAGI API, this operation is `GET /tracer/eval-task/list_eval_tasks/` (base URL `https://api.futureagi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-eval-tasks.md) for the provider-specific parameters and requirements.

