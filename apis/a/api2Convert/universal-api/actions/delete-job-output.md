# Api2Convert: Delete Job Output

Deletes an output file from a job in Api2Convert.

```
POST https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/delete-job-output/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Api2Convert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/delete-job-output/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string",
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/delete-job-output/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string",
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Unique identifier of the job that owns the output file. |
| `fileId` | string | yes | Unique identifier of the output file to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true,
      "file_id": "string",
      "job_id": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean | Whether the output file was deleted. |
| `file_id` | string | Identifier of the deleted output file. |
| `job_id` | string | Identifier of the parent job. |
| `message` | string | Deletion result message. |

## Native endpoint

Through the native Api2Convert API, this operation is `DELETE /jobs/:job_id/output/:file_id` (base URL `https://api.api2convert.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-job-output.md) for the provider-specific parameters and requirements.

