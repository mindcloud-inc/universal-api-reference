# Text to pdf: Delete Async Job

Deletes an asynchronous job from Text to PDF.

```
POST https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/delete-async-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Text to pdf `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/delete-async-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "arguments": {},
    "arguments.jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/delete-async-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "arguments": {},
      "arguments.jobId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `arguments` | object | yes | Tool input arguments object. |
| `arguments.jobId` | string | yes | Unique asynchronous conversion job id to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "message": "string",
        "status_code": 1
      },
      "error": "string",
      "successful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.message` | string | Async job deletion confirmation or provider wrapper message. |
| `data.status_code` | number | Underlying ConvertAPI HTTP status code when returned by Composio. |
| `error` | string | Error message when execution fails. |
| `successful` | boolean | Whether the Composio tool execution succeeded. |

## Native endpoint

Through the native Text to pdf API, this operation is `POST /tools/execute/TEXT_TO_PDF_DELETE_ASYNC_JOB` (base URL `https://backend.composio.dev/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-async-job.md) for the provider-specific parameters and requirements.

