# ClearBounce: Get Batch Verification Results Raw

Retrieves raw batch verification results from ClearBounce.

```
POST https://connect.mindcloud.co/v2/universal/apps/clearBounce/actions/get-batch-verification-results-raw/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClearBounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearBounce/actions/get-batch-verification-results-raw/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearBounce/actions/get-batch-verification-results-raw/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | The batch verification job ID returned by the upload step. |
| `status` | list<string> | no | Optional equality selector for a single verification status. One of: `all`, `deliverable`, `risky`, `undeliverable`, `unknown`. Default: `all`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ClearBounce API returns.

## Native endpoint

Through the native ClearBounce API, this operation is `GET /bulk/results/:jobId` (base URL `https://api.clearbounce.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-verification-results-raw.md) for the provider-specific parameters and requirements.

