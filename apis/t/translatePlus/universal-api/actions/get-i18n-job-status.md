# TranslatePlus: Get I18n Job Status

Retrieves i18n translation job status from TranslatePlus.

```
POST https://connect.mindcloud.co/v2/universal/apps/translatePlus/actions/get-i18n-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TranslatePlus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/translatePlus/actions/get-i18n-job-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/translatePlus/actions/get-i18n-job-status/run', {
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
| `jobId` | string | yes | The i18n translation job UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completed_at": "2026-05-07T12:00:00.000Z",
      "created_at": "2026-05-07T12:00:00.000Z",
      "error_message": "string",
      "failed_keys": 1,
      "file_type": "string",
      "id": "string",
      "job_id": "string",
      "original_filename": "Ava Chen",
      "source_language": "string",
      "status": "string",
      "target_languages": [
        "string"
      ],
      "total_keys": 1,
      "translated_files": [
        {}
      ],
      "translated_keys": 1,
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed_at` | date |  |
| `created_at` | date |  |
| `error_message` | string |  |
| `failed_keys` | number |  |
| `file_type` | string |  |
| `id` | string |  |
| `job_id` | string |  |
| `original_filename` | string |  |
| `source_language` | string |  |
| `status` | string |  |
| `target_languages` | array<string> |  |
| `total_keys` | number |  |
| `translated_files` | array<object> |  |
| `translated_keys` | number |  |
| `updated_at` | date |  |

## Native endpoint

Through the native TranslatePlus API, this operation is `GET /v2/translate/i18n/jobs/{job_id}/status` (base URL `https://api.translateplus.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-i18n-job-status.md) for the provider-specific parameters and requirements.

