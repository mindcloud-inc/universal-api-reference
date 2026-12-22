# Scrapeless: Get Batch Scrape Job Status

Retrieves a batch scrape job status from Scrapeless.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeless/actions/get-batch-scrape-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrapeless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeless/actions/get-batch-scrape-job-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeless/actions/get-batch-scrape-job-status/run', {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completed": 1,
      "data": {
        "html": "string",
        "links": [
          "https://example.com"
        ],
        "markdown": "string",
        "metadata": {
          "<any other metadata>": "string",
          "description": "string",
          "error": "string",
          "language": "string",
          "sourceURL": "https://example.com",
          "statusCode": 1,
          "title": "string"
        },
        "rawHtml": "string",
        "screenshot": "string"
      },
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
| `completed` | number | The number of pages that have been successfully scraped. |
| `data` | array<object> | The data of the batch scrape. |
| `data.html` | string | HTML version of the content on page if `includeHtml`  is true |
| `data.links` | array<string> | List of links on the page if `includeLinks` is true |
| `data.markdown` | string |  |
| `data.metadata` | object |  |
| `data.metadata.<any other metadata>` | string |  |
| `data.metadata.description` | string |  |
| `data.metadata.error` | string | The error message of the page |
| `data.metadata.language` | string |  |
| `data.metadata.sourceURL` | string |  |
| `data.metadata.statusCode` | number | The status code of the page |
| `data.metadata.title` | string |  |
| `data.rawHtml` | string | Raw HTML content of the page if `includeRawHtml`  is true |
| `data.screenshot` | string | Screenshot of the page if `includeScreenshot` is true |
| `status` | string | The current status of the batch scrape. Can be `scraping`, `completed`, or `failed`. |
| `total` | number | The total number of pages that were attempted to be scraped. |

## Native endpoint

Through the native Scrapeless API, this operation is `GET /api/v1/crawler/scrape/batch/:id` (base URL `https://api.scrapeless.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-scrape-job-status.md) for the provider-specific parameters and requirements.

