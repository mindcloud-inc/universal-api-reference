# Firecrawl: Get Batch Scrape Status

Retrieves batch scrape job status from Firecrawl.

```
POST https://connect.mindcloud.co/v2/universal/apps/firecrawl/actions/get-batch-scrape-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firecrawl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firecrawl/actions/get-batch-scrape-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firecrawl/actions/get-batch-scrape-status/run', {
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
| `id` | string | yes | The ID of the batch scrape job |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completed": 1,
      "creditsUsed": 1,
      "data": {
        "markdown": "string",
        "metadata": {
          "cachedAt": "2026-05-07T12:00:00.000Z",
          "cacheState": "string",
          "contentType": "string",
          "creditsUsed": 1,
          "language": "string",
          "proxyUsed": "string",
          "scrapeId": "string",
          "sourceURL": "https://example.com",
          "statusCode": 1,
          "title": "string",
          "url": "https://example.com",
          "viewport": "string"
        }
      },
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "next": "string",
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed` | number |  |
| `creditsUsed` | number |  |
| `data` | array<object> |  |
| `data.markdown` | string |  |
| `data.metadata.cachedAt` | date |  |
| `data.metadata.cacheState` | string |  |
| `data.metadata.contentType` | string |  |
| `data.metadata.creditsUsed` | number |  |
| `data.metadata.language` | string |  |
| `data.metadata.proxyUsed` | string |  |
| `data.metadata.scrapeId` | string |  |
| `data.metadata.sourceURL` | string |  |
| `data.metadata.statusCode` | number |  |
| `data.metadata.title` | string |  |
| `data.metadata.url` | string |  |
| `data.metadata.viewport` | string |  |
| `expiresAt` | date |  |
| `next` | string |  |
| `status` | string |  |
| `total` | number |  |

## Native endpoint

Through the native Firecrawl API, this operation is `GET /batch/scrape/:id` (base URL `https://api.firecrawl.dev/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-scrape-status.md) for the provider-specific parameters and requirements.

