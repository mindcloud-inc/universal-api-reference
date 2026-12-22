# Unstructured: Download Job Output

Downloads job output from Unstructured.

```
POST https://connect.mindcloud.co/v2/universal/apps/unstructured/actions/download-job-output/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unstructured `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unstructured/actions/download-job-output/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unstructured/actions/download-job-output/run', {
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
| `jobId` | string | yes | The job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "downloadUrl": "https://example.com",
      "expiresAt": "string",
      "fileCount": 1,
      "jobId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `downloadUrl` | string | Download URL for job output. |
| `expiresAt` | string | Download expiration timestamp. |
| `fileCount` | number | Number of downloadable files. |
| `jobId` | string | Job ID. |

## Native endpoint

Through the native Unstructured API, this operation is `GET /jobs/:job_id/download` (base URL `https://platform.unstructuredapp.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-job-output.md) for the provider-specific parameters and requirements.

