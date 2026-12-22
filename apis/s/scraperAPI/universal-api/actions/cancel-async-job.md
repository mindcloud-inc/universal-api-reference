# ScraperAPI: Cancel Async Job

Cancels an async scraping job in ScraperAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/scraperAPI/actions/cancel-async-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScraperAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scraperAPI/actions/cancel-async-job/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scraperAPI/actions/cancel-async-job/run', {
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
| `jobId` | string | yes | The async job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attempts": 1,
      "id": "string",
      "meta": {},
      "response": {},
      "status": "string",
      "statusUrl": "https://example.com",
      "supposedToRunAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attempts` | number |  |
| `id` | string |  |
| `meta` | object |  |
| `response` | object |  |
| `status` | string |  |
| `statusUrl` | string |  |
| `supposedToRunAt` | date |  |
| `url` | string |  |

## Native endpoint

Through the native ScraperAPI API, this operation is `DELETE https://async.scraperapi.com/jobs/:jobId` (base URL `https://api.scraperapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-async-job.md) for the provider-specific parameters and requirements.

