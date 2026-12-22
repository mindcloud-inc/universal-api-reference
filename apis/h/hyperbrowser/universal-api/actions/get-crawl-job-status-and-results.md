# Hyperbrowser: Get Crawl Job Status and Results



```
POST https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/get-crawl-job-status-and-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperbrowser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/get-crawl-job-status-and-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperbrowser/actions/get-crawl-job-status-and-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Crawl job identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchSize": 1,
      "currentPageBatch": 1,
      "data": [
        {}
      ],
      "error": "string",
      "jobId": "string",
      "status": "string",
      "totalCrawledPages": 1,
      "totalPageBatches": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchSize` | number |  |
| `currentPageBatch` | number |  |
| `data` | array<object> |  |
| `error` | string |  |
| `jobId` | string |  |
| `status` | string |  |
| `totalCrawledPages` | number |  |
| `totalPageBatches` | number |  |

## Native endpoint

Through the native Hyperbrowser API, this operation is `GET /api/crawl/:id` (base URL `https://api.hyperbrowser.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-crawl-job-status-and-results.md) for the provider-specific parameters and requirements.

