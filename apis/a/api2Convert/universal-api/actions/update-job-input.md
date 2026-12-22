# Api2Convert: Update Job Input

Updates an input file for a job in Api2Convert.

```
POST https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/update-job-input/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Api2Convert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/update-job-input/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string",
    "fileId": "string",
    "credentialsPatch": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/update-job-input/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string",
      "fileId": "string",
      "credentialsPatch": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Unique identifier of the job that owns the input file. |
| `fileId` | string | yes | Unique identifier of the input file to update. |
| `credentialsPatch` | object | yes | Patch payload that updates credentials for the input file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checksum": "string",
      "content_type": "string",
      "created_at": "string",
      "credentials": [
        {}
      ],
      "engine": "string",
      "filename": "Ava Chen",
      "hash": "string",
      "id": "string",
      "metadata": {},
      "modified_at": "string",
      "options": {},
      "parameters": [
        {}
      ],
      "size": 1,
      "source": "string",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checksum` | string | Input file checksum. |
| `content_type` | string | Input file MIME type. |
| `created_at` | string | Creation timestamp. |
| `credentials` | array<object> | Stored credentials for the input file. |
| `engine` | string | Download engine used for the input file. |
| `filename` | string | Input file name. |
| `hash` | string | Input file hash. |
| `id` | string | Input file identifier. |
| `metadata` | object | Input file metadata. |
| `modified_at` | string | Last modification timestamp. |
| `options` | object | Input file options. |
| `parameters` | array<object> | Additional input parameters. |
| `size` | number | Input file size in bytes. |
| `source` | string | Source URI or identifier for the input file. |
| `status` | string | Input file status. |
| `type` | string | How the input file was provided. |

## Native endpoint

Through the native Api2Convert API, this operation is `PATCH /jobs/:job_id/input/:file_id` (base URL `https://api.api2convert.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-job-input.md) for the provider-specific parameters and requirements.

