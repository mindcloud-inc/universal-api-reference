# Api2Convert: Get Job Conversion

Retrieves a job conversion from Api2Convert.

```
POST https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/get-job-conversion/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Api2Convert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/get-job-conversion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string",
    "conversionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/get-job-conversion/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string",
      "conversionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | ID of the job. |
| `conversionId` | string | yes | ID of the conversion. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "id": "string",
      "metadata": {},
      "options": {},
      "output_target": [
        {}
      ],
      "target": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Conversion category. |
| `id` | string | Identifier of the job conversion. |
| `metadata` | object | Conversion metadata. |
| `options` | object | Selected conversion options. |
| `output_target` | array<object> | Configured output targets. |
| `target` | string | Target conversion format. |

## Native endpoint

Through the native Api2Convert API, this operation is `GET /jobs/:job_id/conversions/:conversion_id` (base URL `https://api.api2convert.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-conversion.md) for the provider-specific parameters and requirements.

