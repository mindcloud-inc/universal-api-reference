# Api2Convert: Get Monthly Statistics

Retrieves statistics for a specific month from Api2Convert.

```
POST https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/get-monthly-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Api2Convert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/get-monthly-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "month": "string",
    "filter": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/get-monthly-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "month": "string",
      "filter": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `month` | string | yes | Month in yyyy-mm format. |
| `filter` | string | yes | Statistics scope filter: single or all. One of: `0`, `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completed_jobs": "string",
      "conversion_minutes": "string",
      "created_at": "string",
      "failed_jobs": "string",
      "input_traffic": "string",
      "job_counter": "string",
      "output_traffic": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed_jobs` | string | Number of completed jobs. |
| `conversion_minutes` | string | Conversion minutes consumed. |
| `created_at` | string | Statistics bucket timestamp. |
| `failed_jobs` | string | Number of failed jobs. |
| `input_traffic` | string | Input traffic amount. |
| `job_counter` | string | Number of jobs in the bucket. |
| `output_traffic` | string | Output traffic amount. |

## Native endpoint

Through the native Api2Convert API, this operation is `GET /stats/month/:month/:filter` (base URL `https://api.api2convert.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-monthly-statistics.md) for the provider-specific parameters and requirements.

