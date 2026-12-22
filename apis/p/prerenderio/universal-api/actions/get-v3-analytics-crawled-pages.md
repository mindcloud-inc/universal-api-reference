# Prerender.io: List Analytics Crawled Pages

Retrieves analytics crawled pages from Prerender.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-analytics-crawled-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prerender.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-analytics-crawled-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cache_hit": 1,
    "crawlers": "string",
    "date_from": "string",
    "date_to": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-analytics-crawled-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cache_hit": 1,
      "crawlers": "string",
      "date_from": "string",
      "date_to": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `adaptive_type` | string | no |  |
| `cache_hit` | list<number> | yes |  |
| `crawlers` | list<string> | yes |  |
| `date_from` | string | yes |  |
| `date_to` | string | yes |  |
| `domain` | string | no |  |
| `page` | number | no |  |
| `page_size` | number | no |  |
| `q` | string | no |  |
| `q_condition` | string | no |  |
| `response_time_high` | number | no |  |
| `response_time_low` | number | no |  |
| `sort` | string | no |  |
| `sort_direction` | string | no |  |
| `status_code` | number | no |  |
| `status_code_high` | number | no |  |
| `status_code_low` | number | no |  |
| `timedout` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Prerender.io API, this operation is `GET /v3/analytics/crawled-pages` (base URL `https://api.prerender.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-v3-analytics-crawled-pages.md) for the provider-specific parameters and requirements.

