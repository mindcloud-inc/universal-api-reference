# Shuffler: Get Execution Results

Retrieves execution results from Shuffler.

```
POST https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/get-execution-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shuffler `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/get-execution-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authorization": "string",
    "executionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/get-execution-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "authorization": "string",
      "executionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `authorization` | string | yes | Execution authorization token. |
| `executionId` | string | yes | Execution identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authorization": "string",
      "executionId": "string",
      "result": "string",
      "status": "string",
      "type": "string",
      "workflowId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authorization` | string |  |
| `executionId` | string |  |
| `result` | string |  |
| `status` | string |  |
| `type` | string |  |
| `workflowId` | string |  |

## Native endpoint

Through the native Shuffler API, this operation is `POST /streams/results` (base URL `https://shuffler.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-execution-results.md) for the provider-specific parameters and requirements.

