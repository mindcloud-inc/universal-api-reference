# WebScraper.IO: Enable Sitemap Scheduler

Enables scheduler settings for a sitemap in WebScraper.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/enable-sitemap-scheduler/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebScraper.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/enable-sitemap-scheduler/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cronDay": "string",
    "cronHour": "string",
    "cronMinute": "string",
    "cronMonth": "string",
    "cronTimezone": "string",
    "cronWeekday": "string",
    "driver": "string",
    "pageLoadDelay": 1,
    "proxy": "string",
    "requestInterval": 1,
    "sitemapId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/enable-sitemap-scheduler/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cronDay": "string",
      "cronHour": "string",
      "cronMinute": "string",
      "cronMonth": "string",
      "cronTimezone": "string",
      "cronWeekday": "string",
      "driver": "string",
      "pageLoadDelay": 1,
      "proxy": "string",
      "requestInterval": 1,
      "sitemapId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cronDay` | string | yes | Cron day-of-month expression. |
| `cronHour` | string | yes | Cron hour expression. |
| `cronMinute` | string | yes | Cron minute expression. |
| `cronMonth` | string | yes | Cron month expression. |
| `cronTimezone` | string | yes | Timezone for the cron schedule. |
| `cronWeekday` | string | yes | Cron weekday expression. |
| `driver` | string | yes | Scraping driver: fast or fulljs. |
| `pageLoadDelay` | number | yes | Delay after page load in milliseconds. |
| `proxy` | string | yes | Proxy region code. |
| `requestInterval` | number | yes | Delay between requests in milliseconds. |
| `sitemapId` | number | yes | The Web Scraper sitemap ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | string |  |

## Native endpoint

Through the native WebScraper.IO API, this operation is `POST /sitemap/:sitemapId/enable-scheduler` (base URL `https://api.webscraper.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enable-sitemap-scheduler.md) for the provider-specific parameters and requirements.

