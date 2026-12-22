# ConvertHub: Delete Conversion File

Deletes a completed conversion file from ConvertHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/delete-conversion-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ConvertHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/delete-conversion-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "job_123e4567-e89b-12d3-a456-426614174000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/delete-conversion-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "job_123e4567-e89b-12d3-a456-426614174000"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Example: `job_123e4567-e89b-12d3-a456-426614174000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted_at": "string",
      "job_id": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted_at` | string |  |
| `job_id` | string |  |
| `message` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native ConvertHub API, this operation is `DELETE /v2/jobs/:jobId/destroy` (base URL `https://api.converthub.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-conversion-file.md) for the provider-specific parameters and requirements.

