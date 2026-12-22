# Simple Analytics: Get Filtered Stats

Retrieves filtered stats from Simple Analytics.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/get-filtered-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simple Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/get-filtered-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hostname": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/get-filtered-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hostname": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hostname` | string | yes | Website hostname to query. |
| `start` | string | no | Start date like 2026-04-01, today, or today-30d. |
| `end` | string | no | End date like 2026-04-14, yesterday, or today. |
| `limit` | string | no | Limit returned breakdown rows between 1 and 1000. |
| `timezone` | string | no | Timezone like Europe/Amsterdam or UTC. |
| `info` | string | no | Include informational helper fields in the response. |
| `callback` | string | no | Wrap the response in a JSONP callback. |
| `events` | string | no | Comma-separated event names or * to return all events. |
| `interval` | string | no | Histogram interval: hour, day, week, month, or year. |
| `fields` | string | no | Comma-separated fields like histogram,pages,countries or seconds_on_page. |
| `page` | string | no | Filter by one page path. |
| `pages` | string | no | Filter by comma-separated page paths or wildcard patterns. |
| `country` | string | no | Filter by one country code. |
| `referrer` | string | no | Filter by one normalized referrer. |
| `utm_source` | string | no | Filter by one UTM source. |
| `utm_medium` | string | no | Filter by one UTM medium. |
| `utm_campaign` | string | no | Filter by one UTM campaign. |
| `utm_content` | string | no | Filter by one UTM content. |
| `utm_term` | string | no | Filter by one UTM term. |
| `browser_name` | string | no | Filter by one browser name. |
| `os_name` | string | no | Filter by one operating system name. |
| `device_type` | string | no | Filter by one device type. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Simple Analytics API returns.

## Native endpoint

Through the native Simple Analytics API, this operation is `GET /{{hostname}}.json` (base URL `https://simpleanalytics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-filtered-stats.md) for the provider-specific parameters and requirements.

