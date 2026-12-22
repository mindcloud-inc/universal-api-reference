# HasData: List Batch Scrape Results

Retrieves results for a HasData batch scrape job.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/list-batch-scrape-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/list-batch-scrape-results/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/list-batch-scrape-results/run', {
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
| `jobId` | string | yes | Batch scrape job ID. |
| `limit` | number | no | Maximum number of results per page. |
| `page` | number | no | Result page number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "limit": 1,
      "page": 1,
      "results": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `limit` | number | Requested page size. |
| `page` | number | Current results page. |
| `results` | array<object> | Batch result rows. |
| `total` | number | Total available batch results. |

## Native endpoint

Through the native HasData API, this operation is `GET /scrape/batch/web/:jobId/results` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-batch-scrape-results.md) for the provider-specific parameters and requirements.

