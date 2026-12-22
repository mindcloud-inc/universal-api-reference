# Opportify: Get Email Batch Status

Retrieves the status of an email batch job in Opportify.

```
POST https://connect.mindcloud.co/v2/universal/apps/opportify/actions/get-email-batch-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Opportify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/opportify/actions/get-email-batch-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/opportify/actions/get-email-batch-status/run', {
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
| `jobId` | string | yes | The unique identifier of the batch job to retrieve status for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "downloadUrls": {},
      "jobId": "string",
      "name": "Ava Chen",
      "progress": 1,
      "status": "string",
      "statusDescription": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `downloadUrls` | object | Available download URLs for the batch job results. Only present when status is "COMPLETED". |
| `jobId` | string | Unique identifier for the batch job. |
| `name` | string | Name of the batch job, if provided. |
| `progress` | number | Percentage of completion for the batch job (0-100). |
| `status` | string | Current status of the batch job. Allowed values: `QUEUED`, `PROCESSING`, `COMPLETED`, `ERROR`. Example: `COMPLETED`. |
| `statusDescription` | string | Description of the status, particularly useful when status is ERROR. |

## Native endpoint

Through the native Opportify API, this operation is `GET /email/batch/:jobId` (base URL `https://api.opportify.ai/insights/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-batch-status.md) for the provider-specific parameters and requirements.

