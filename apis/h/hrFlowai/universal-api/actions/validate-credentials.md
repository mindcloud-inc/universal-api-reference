# HrFlow.ai: Validate Credentials

Verifies HrFlow.ai API credentials and retrieves team details.

```
POST https://connect.mindcloud.co/v2/universal/apps/hrFlowai/actions/validate-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HrFlow.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hrFlowai/actions/validate-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hrFlowai/actions/validate-credentials/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native HrFlow.ai API returns.

## Native endpoint

Through the native HrFlow.ai API, this operation is `GET /v1/auth` (base URL `https://api.hrflow.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-credentials.md) for the provider-specific parameters and requirements.

