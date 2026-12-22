# Prerender.io: List Aggregated Metrics Cache Hits Ratio Summary

Retrieves a cache hits ratio summary from Prerender.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v4-aggregated-metrics-cache-hits-ratio-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prerender.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v4-aggregated-metrics-cache-hits-ratio-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "crawlers": "string",
    "dateFrom": "string",
    "dateTo": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v4-aggregated-metrics-cache-hits-ratio-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "crawlers": "string",
      "dateFrom": "string",
      "dateTo": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `crawlers` | list<string> | yes |  |
| `dateFrom` | string | yes |  |
| `dateTo` | string | yes |  |
| `domain` | string | no |  |
| `firstDayOfWeek` | number | no | First day of the week (0 = Sunday, 1 = Monday, etc.) |
| `timezone` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | object |  |

## Native endpoint

Through the native Prerender.io API, this operation is `GET /v4/aggregated-metrics/cache-hits-ratio-summary` (base URL `https://api.prerender.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-v4-aggregated-metrics-cache-hits-ratio-summary.md) for the provider-specific parameters and requirements.

