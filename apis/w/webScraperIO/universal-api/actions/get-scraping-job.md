# WebScraper.IO: Get Scraping Job

Retrieves a specific scraping job from WebScraper.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/get-scraping-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebScraper.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/get-scraping-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scrapingJobId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/get-scraping-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scrapingJobId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scrapingJobId` | number | yes | The Web Scraper scraping job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customId": "string",
      "driver": "string",
      "id": 1,
      "jobsEmpty": 1,
      "jobsExecuted": 1,
      "jobsFailed": 1,
      "jobsNoValue": 1,
      "jobsScheduled": 1,
      "pageLoadDelay": 1,
      "requestInterval": 1,
      "scheduled": 1,
      "scrapingDuration": 1,
      "sitemapId": 1,
      "sitemapName": "Ava Chen",
      "status": "string",
      "storedRecordCount": 1,
      "testRun": 1,
      "timeCreated": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customId` | string |  |
| `driver` | string |  |
| `id` | number |  |
| `jobsEmpty` | number |  |
| `jobsExecuted` | number |  |
| `jobsFailed` | number |  |
| `jobsNoValue` | number |  |
| `jobsScheduled` | number |  |
| `pageLoadDelay` | number |  |
| `requestInterval` | number |  |
| `scheduled` | number |  |
| `scrapingDuration` | number |  |
| `sitemapId` | number |  |
| `sitemapName` | string |  |
| `status` | string |  |
| `storedRecordCount` | number |  |
| `testRun` | number |  |
| `timeCreated` | number |  |

## Native endpoint

Through the native WebScraper.IO API, this operation is `GET /scraping-job/:scrapingJobId` (base URL `https://api.webscraper.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scraping-job.md) for the provider-specific parameters and requirements.

