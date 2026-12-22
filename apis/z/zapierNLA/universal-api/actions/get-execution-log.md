# Zapier NLA: Get Execution Log



```
POST https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/get-execution-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zapier NLA `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/get-execution-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "execution_log_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/get-execution-log/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "execution_log_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `execution_log_id` | string | yes | Execution log UUID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action_used": "string",
      "additional_results": [
        {}
      ],
      "assistant_hint": "string",
      "error": "string",
      "id": "string",
      "input_params": {},
      "result": {},
      "result_field_labels": {},
      "review_url": "https://example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action_used` | string |  |
| `additional_results` | array<object> |  |
| `assistant_hint` | string |  |
| `error` | string |  |
| `id` | string |  |
| `input_params` | object |  |
| `result` | object |  |
| `result_field_labels` | object |  |
| `review_url` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Zapier NLA API, this operation is `GET /api/v1/execution-log/:execution_log_id/` (base URL `https://actions.zapier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-execution-log.md) for the provider-specific parameters and requirements.

