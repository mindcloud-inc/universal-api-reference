# WebScraper.IO: Get Scraping Job Data Quality

Retrieves data quality statistics for a WebScraper.IO scraping job.

```
POST https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/get-scraping-job-data-quality/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebScraper.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/get-scraping-job-data-quality/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/get-scraping-job-data-quality/run', {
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
      "maxEmptyPagesPercent": {
        "expected": 1,
        "got": 1,
        "success": true
      },
      "maxFailedPagesPercent": {
        "expected": 1,
        "got": 1,
        "success": true
      },
      "maxNoValuePagesPercent": {
        "expected": 1,
        "got": 1,
        "success": true
      },
      "minColumnRecords": {
        "title": {
          "expected": 1,
          "got": 1,
          "success": true
        }
      },
      "minRecordCount": {
        "expected": 1,
        "got": 1,
        "success": true
      },
      "overallDataQualitySuccess": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `maxEmptyPagesPercent.expected` | number |  |
| `maxEmptyPagesPercent.got` | number |  |
| `maxEmptyPagesPercent.success` | boolean |  |
| `maxFailedPagesPercent.expected` | number |  |
| `maxFailedPagesPercent.got` | number |  |
| `maxFailedPagesPercent.success` | boolean |  |
| `maxNoValuePagesPercent.expected` | number |  |
| `maxNoValuePagesPercent.got` | number |  |
| `maxNoValuePagesPercent.success` | boolean |  |
| `minColumnRecords.title.expected` | number |  |
| `minColumnRecords.title.got` | number |  |
| `minColumnRecords.title.success` | boolean |  |
| `minRecordCount.expected` | number |  |
| `minRecordCount.got` | number |  |
| `minRecordCount.success` | boolean |  |
| `overallDataQualitySuccess` | boolean |  |

## Native endpoint

Through the native WebScraper.IO API, this operation is `GET /scraping-job/:scrapingJobId/data-quality` (base URL `https://api.webscraper.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scraping-job-data-quality.md) for the provider-specific parameters and requirements.

