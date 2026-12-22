# HasData: Submit Batch Scrape Job

Submits a batch web scrape job to HasData.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/submit-batch-scrape-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/submit-batch-scrape-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requests[].url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/submit-batch-scrape-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requests[].url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requests[].aiExtractRules` | object | no | Structured extraction schema for this batch item. |
| `requests[].outputFormat[]` | array<string> | no | Formats to return for this batch item. |
| `requests[].url` | string | yes | Public URL to scrape for this batch item. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobId` | string | Created batch job identifier. |
| `status` | string | Batch submission status. |

## Native endpoint

Through the native HasData API, this operation is `POST /scrape/batch/web` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/submit-batch-scrape-job.md) for the provider-specific parameters and requirements.

