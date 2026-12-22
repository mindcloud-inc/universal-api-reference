# Simple Analytics: Get UTM Campaigns Breakdown

Retrieves a UTM campaign breakdown from Simple Analytics.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/get-utm-campaigns-breakdown/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simple Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/get-utm-campaigns-breakdown/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/get-utm-campaigns-breakdown/run', {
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
| `hostname` | string | yes |  |
| `start` | string | no |  |
| `end` | string | no |  |
| `timezone` | string | no |  |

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
      "path": "string",
      "start": "string",
      "timezone": "string",
      "url": "https://example.com",
      "utm_campaigns": [
        {}
      ],
      "version": 1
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
| `ok` | boolean | Whether the UTM campaigns breakdown response is valid. |
| `path` | string | Path segment covered by the report. |
| `start` | string | Start timestamp for the requested reporting window. |
| `timezone` | string | Timezone applied to the report. |
| `url` | string | Canonical website URL. |
| `utm_campaigns` | array<object> | Top UTM campaigns with aggregated pageviews and visitors. |
| `version` | number | Simple Analytics API version used for the response. |

## Native endpoint

Through the native Simple Analytics API, this operation is `GET /{{hostname}}.json` (base URL `https://simpleanalytics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-utm-campaigns-breakdown.md) for the provider-specific parameters and requirements.

