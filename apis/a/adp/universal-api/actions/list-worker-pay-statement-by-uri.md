# ADP: Get Worker Pay Statement



```
POST https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-worker-pay-statement-by-uri/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ADP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-worker-pay-statement-by-uri/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "aoid": "string",
    "payStatementId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-worker-pay-statement-by-uri/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "aoid": "string",
      "payStatementId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `aoid` | string | yes | The ADP associate object identifier for the worker whose pay statement should be returned. |
| `payStatementId` | string | yes | The pay statement identifier returned by List Worker Pay Statements. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ADP API returns.

## Native endpoint

Through the native ADP API, this operation is `GET payroll/v1/workers/:aoid/organizational-pay-statements/:payStatementId` (base URL `https://api.adp.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-worker-pay-statement-by-uri.md) for the provider-specific parameters and requirements.

