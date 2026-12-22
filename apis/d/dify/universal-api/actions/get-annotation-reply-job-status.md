# Dify: Get Annotation Reply Job Status

Retrieves annotation reply job status from Dify.

```
POST https://connect.mindcloud.co/v2/universal/apps/dify/actions/get-annotation-reply-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dify/actions/get-annotation-reply-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "action": "string",
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dify/actions/get-annotation-reply-job-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "action": "string",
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
| `action` | string | yes | Annotation reply action. |
| `jobId` | string | yes | Annotation reply job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorMsg": "string",
      "jobId": "string",
      "jobStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorMsg` | string |  |
| `jobId` | string |  |
| `jobStatus` | string |  |

## Native endpoint

Through the native Dify API, this operation is `GET /apps/annotation-reply/:action/status/:job_id` (base URL `https://api.dify.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-annotation-reply-job-status.md) for the provider-specific parameters and requirements.

