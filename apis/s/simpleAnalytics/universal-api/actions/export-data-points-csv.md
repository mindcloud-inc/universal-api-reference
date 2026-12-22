# Simple Analytics: Export Data Points CSV

Exports raw data points from Simple Analytics in CSV.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/export-data-points-csv/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simple Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/export-data-points-csv/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hostname": "Ava Chen",
    "start": "string",
    "end": "string",
    "fields": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/export-data-points-csv/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hostname": "Ava Chen",
      "start": "string",
      "end": "string",
      "fields": "string",
      "type": "string"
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
| `start` | string | yes |  |
| `end` | string | yes |  |
| `fields` | string | yes |  |
| `type` | string | yes |  |
| `timezone` | string | no |  |
| `robots` | boolean | no | Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "csv": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `csv` | string | Raw CSV export body returned by the Simple Analytics export API. |

## Native endpoint

Through the native Simple Analytics API, this operation is `GET /api/export/datapoints` (base URL `https://simpleanalytics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-data-points-csv.md) for the provider-specific parameters and requirements.

