# Simple Analytics: Get Page Stats

Retrieves stats for a specific page in Simple Analytics.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/get-page-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simple Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/get-page-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hostname": "Ava Chen",
    "pagePath": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/get-page-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hostname": "Ava Chen",
      "pagePath": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hostname` | string | yes | Website hostname to query, for example `simpleanalytics.com`. |
| `pagePath` | string | yes | Path segment without the `.json` suffix, for example `contact` or `blog/my-post`. |
| `start` | string | no | Start date or placeholder such as `yesterday`. |
| `end` | string | no | End date or placeholder such as `today`. |
| `fields` | string | no | Comma-separated stats fields such as `pageviews,visitors`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "docs": "string",
      "end": "string",
      "generated_in_ms": 1,
      "hostname": "Ava Chen",
      "info": true,
      "ok": true,
      "pageviews": 1,
      "path": "string",
      "start": "string",
      "timezone": "string",
      "url": "https://example.com",
      "version": 1,
      "visitors": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `docs` | string | Documentation URL returned by the API. |
| `end` | string | End timestamp for the requested reporting window. |
| `generated_in_ms` | number | Server-side generation time in milliseconds. |
| `hostname` | string | Hostname queried for analytics. |
| `info` | boolean | Whether informational fields are included. |
| `ok` | boolean | Whether the stats response is valid. |
| `pageviews` | number | Total pageviews in the reporting window. |
| `path` | string | Path segment covered by the report. |
| `start` | string | Start timestamp for the requested reporting window. |
| `timezone` | string | Timezone applied to the report. |
| `url` | string | Canonical website URL. |
| `version` | number | Simple Analytics API version used for the response. |
| `visitors` | number | Total visitors in the reporting window. |

## Native endpoint

Through the native Simple Analytics API, this operation is `GET /{{hostname}}/{{pagePath}}.json` (base URL `https://simpleanalytics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page-stats.md) for the provider-specific parameters and requirements.

