# WebScraper.IO: Download Scraping Job XLSX

Downloads scraping job data as XLSX from WebScraper.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/download-scraping-job-xlsx/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebScraper.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/download-scraping-job-xlsx/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/download-scraping-job-xlsx/run', {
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
| `scrapingJobId` | number | yes | Scraping job identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `raw` | boolean | no | Return raw exported data when true. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | XLSX export content. |

## Native endpoint

Through the native WebScraper.IO API, this operation is `GET /scraping-job/:scrapingJobId/xlsx` (base URL `https://api.webscraper.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-scraping-job-xlsx.md) for the provider-specific parameters and requirements.

