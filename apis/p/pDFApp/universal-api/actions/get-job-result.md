# PDF-app: Get Job Result

Retrieves an async job result from PDF-app.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/get-job-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF-app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/get-job-result/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/get-job-result/run', {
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
| `jobId` | string | yes | The asynchronous job ID to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Created_date": "string",
      "CreditzConsumed": 1,
      "extraction_results": [
        "string"
      ],
      "job_id": "string",
      "message": "string",
      "status": "string",
      "statusCode": 1,
      "URLs": [
        "https://example.com"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Created_date` | string |  |
| `CreditzConsumed` | number |  |
| `extraction_results` | array |  |
| `job_id` | string |  |
| `message` | string |  |
| `status` | string |  |
| `statusCode` | number |  |
| `URLs` | array<string> |  |

## Native endpoint

Through the native PDF-app API, this operation is `GET /async_jobid_check` (base URL `https://api.pdf-app.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-result.md) for the provider-specific parameters and requirements.

