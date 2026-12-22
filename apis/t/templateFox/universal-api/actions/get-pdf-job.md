# TemplateFox: Get PDF Job

Retrieves a PDF job from TemplateFox.

```
POST https://connect.mindcloud.co/v2/universal/apps/templateFox/actions/get-pdf-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TemplateFox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/templateFox/actions/get-pdf-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "550e8400-e29b-41d4-a716-446655440000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/templateFox/actions/get-pdf-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "550e8400-e29b-41d4-a716-446655440000"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Async PDF job ID. Example: `550e8400-e29b-41d4-a716-446655440000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completed_at": "string",
      "created_at": "string",
      "error_code": "string",
      "error_message": "string",
      "export_type": "string",
      "filename": "Ava Chen",
      "id": "string",
      "result_expires_at": "string",
      "result_filename": "Ava Chen",
      "result_s3_bucket": "string",
      "result_s3_key": "string",
      "result_url": "https://example.com",
      "status": "string",
      "store_s3": true,
      "template_id": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed_at` | string |  |
| `created_at` | string |  |
| `error_code` | string |  |
| `error_message` | string |  |
| `export_type` | string |  |
| `filename` | string |  |
| `id` | string |  |
| `result_expires_at` | string |  |
| `result_filename` | string |  |
| `result_s3_bucket` | string |  |
| `result_s3_key` | string |  |
| `result_url` | string |  |
| `status` | string |  |
| `store_s3` | boolean |  |
| `template_id` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native TemplateFox API, this operation is `GET /v1/pdf/jobs/{{job_id}}` (base URL `https://api.templatefox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pdf-job.md) for the provider-specific parameters and requirements.

