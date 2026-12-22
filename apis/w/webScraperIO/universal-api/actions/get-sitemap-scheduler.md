# WebScraper.IO: Get Sitemap Scheduler

Retrieves scheduler settings for a sitemap from WebScraper.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/get-sitemap-scheduler/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebScraper.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/get-sitemap-scheduler/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sitemapId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webScraperIO/actions/get-sitemap-scheduler/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `sitemapId` | number | yes | The Web Scraper sitemap ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cronDay": "string",
      "cronHour": "string",
      "cronMinute": "string",
      "cronMonth": "string",
      "cronTimezone": "string",
      "cronWeekday": "string",
      "driver": "string",
      "pageLoadDelay": 1,
      "priority": 1,
      "proxy": "string",
      "requestInterval": 1,
      "schedulerEnabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cronDay` | string |  |
| `cronHour` | string |  |
| `cronMinute` | string |  |
| `cronMonth` | string |  |
| `cronTimezone` | string |  |
| `cronWeekday` | string |  |
| `driver` | string |  |
| `pageLoadDelay` | number |  |
| `priority` | number |  |
| `proxy` | string |  |
| `requestInterval` | number |  |
| `schedulerEnabled` | boolean |  |

## Native endpoint

Through the native WebScraper.IO API, this operation is `GET /sitemap/:sitemapId/scheduler` (base URL `https://api.webscraper.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sitemap-scheduler.md) for the provider-specific parameters and requirements.

