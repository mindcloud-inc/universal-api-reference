# Celigo: Get Job Family



```
POST https://connect.mindcloud.co/v2/universal/apps/celigo/actions/get-job-family/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Celigo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/celigo/actions/get-job-family/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "6798e7a330f8f5fb4c2ee2fb"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/celigo/actions/get-job-family/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "6798e7a330f8f5fb4c2ee2fb"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Job ID, typically a parent flow-run job. Returns the job with its child step jobs under children. Example: `6798e7a330f8f5fb4c2ee2fb`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Celigo API returns.

## Native endpoint

Through the native Celigo API, this operation is `GET /jobs/:jobId/family` (base URL `https://{{credentials.apiHost}}/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-family.md) for the provider-specific parameters and requirements.

