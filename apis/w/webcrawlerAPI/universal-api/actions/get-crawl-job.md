# Webcrawler API: Get Crawl Job

Retrieves crawl job status and results from Webcrawler API.

```
POST https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/get-crawl-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webcrawler API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/get-crawl-job/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/get-crawl-job/run', {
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
| `id` | string | yes | Crawl job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowSubdomains": true,
      "blacklistRegexp": "string",
      "crawlerId": "string",
      "createdAt": "string",
      "finishedAt": "string",
      "id": "string",
      "itemsLimit": 1,
      "jobItems": [
        {}
      ],
      "maxDepth": 1,
      "orgId": "string",
      "recommendedPullDelayMs": 1,
      "respectRobotsTxt": true,
      "scrapeType": "string",
      "status": "string",
      "updatedAt": "string",
      "url": "https://example.com",
      "webhookUrl": "https://example.com",
      "whitelistRegexp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowSubdomains` | boolean | Whether subdomains are included in the crawl when configured. |
| `blacklistRegexp` | string | Optional exclusion pattern applied to crawled URLs. |
| `crawlerId` | string | Provider crawler identifier when returned. |
| `createdAt` | string | Creation timestamp for the crawl job. |
| `finishedAt` | string | Completion timestamp for the crawl job when available. |
| `id` | string | Crawl job identifier. |
| `itemsLimit` | number | Configured item limit for the crawl. |
| `jobItems` | array<object> | Per-page crawl item results returned by the provider. |
| `maxDepth` | number | Configured crawl depth. |
| `orgId` | string | Organization identifier that owns the crawl job. |
| `recommendedPullDelayMs` | number | Suggested delay before polling the job again. |
| `respectRobotsTxt` | boolean | Whether the crawl respects robots.txt. |
| `scrapeType` | string | Configured crawl output format. |
| `status` | string | Current crawl job status. |
| `updatedAt` | string | Last update timestamp for the crawl job. |
| `url` | string | Root URL for the crawl job. |
| `webhookUrl` | string | Optional webhook URL configured for the crawl job. |
| `whitelistRegexp` | string | Optional inclusion pattern applied to crawled URLs. |

## Native endpoint

Through the native Webcrawler API API, this operation is `GET /v1/job/:id` (base URL `https://api.webcrawlerapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-crawl-job.md) for the provider-specific parameters and requirements.

