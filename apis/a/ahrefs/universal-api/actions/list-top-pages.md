# Ahrefs: List Top Pages



```
POST https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/list-top-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ahrefs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/list-top-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "string",
    "date": "2026-05-07T12:00:00.000Z",
    "select": "url,sum_traffic,keywords,value"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/list-top-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "select": "url,sum_traffic,keywords,value"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `target` | string | yes | Domain or URL to analyze. |
| `date` | date | yes | Report date in YYYY-MM-DD format. |
| `select` | string | yes | Comma-separated top-page columns to return. Default: `url,sum_traffic,keywords,value`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "keywords": 1,
      "sumTraffic": 1,
      "url": "https://example.com",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `keywords` | number | Total number of organic keywords the page ranks for. |
| `sumTraffic` | number | Estimated monthly organic search traffic for the page. |
| `url` | string | Ranking page URL. |
| `value` | number | Estimated monthly organic traffic value in USD cents. |

## Native endpoint

Through the native Ahrefs API, this operation is `GET /site-explorer/top-pages` (base URL `https://api.ahrefs.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-top-pages.md) for the provider-specific parameters and requirements.

