# FutureAGI: List Custom Eval Configs



```
POST https://connect.mindcloud.co/v2/universal/apps/futureAGI/actions/list-custom-eval-configs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FutureAGI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/futureAGI/actions/list-custom-eval-configs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/futureAGI/actions/list-custom-eval-configs/run', {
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
      "result": [
        {
          "errorLocalizer": true,
          "evalTemplate": "string",
          "id": "string",
          "name": "Ava Chen",
          "project": "string"
        }
      ],
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | array<object> |  |
| `result[].errorLocalizer` | boolean |  |
| `result[].evalTemplate` | string |  |
| `result[].id` | string |  |
| `result[].name` | string |  |
| `result[].project` | string |  |
| `status` | boolean |  |

## Native endpoint

Through the native FutureAGI API, this operation is `GET /tracer/custom-eval-config/list_custom_eval_configs/` (base URL `https://api.futureagi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-eval-configs.md) for the provider-specific parameters and requirements.

