# Better Stack Telemetry: Update Source

Updates an existing telemetry source in Better Stack Telemetry.

```
POST https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/update-source/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Better Stack Telemetry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/update-source/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sourceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/update-source/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sourceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sourceId` | string | yes | ID of the source to update |
| `name` | string | no | Source name |
| `ingestingPaused` | boolean | no | Whether ingesting is paused for the source |
| `sourceGroupId` | number | no | Source group to attach the source to |
| `liveTailPattern` | string | no | Pattern used for live tail display |
| `logsRetention` | number | no | Data retention for logs in days |
| `metricsRetention` | number | no | Data retention for metrics in days |
| `vrlTransformation` | string | no | VRL transformation to apply to ingested data |
| `scrapeUrls[]` | array<string> | no | URLs to scrape for prometheus_scrape and similar platforms |
| `scrapeFrequencySecs` | number | no | How often to scrape the URLs |
| `scrapeRequestHeaders[]` | array<object> | no | Request headers for scrape requests as an array of objects with name and value |
| `scrapeRequestBasicAuthUser` | string | no | Basic auth username for scrape requests |
| `scrapeRequestBasicAuthPassword` | string | no | Basic auth password for scrape requests |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Better Stack Telemetry API returns.

## Native endpoint

Through the native Better Stack Telemetry API, this operation is `PATCH /api/v1/sources/:source_id` (base URL `https://telemetry.betterstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-source.md) for the provider-specific parameters and requirements.

