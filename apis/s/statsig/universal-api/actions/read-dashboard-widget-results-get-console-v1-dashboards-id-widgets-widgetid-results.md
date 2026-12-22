# Statsig: Read Dashboard Widget Results

Retrieves dashboard widget results from Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/read-dashboard-widget-results-get-console-v1-dashboards-id-widgets-widgetid-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/read-dashboard-widget-results-get-console-v1-dashboards-id-widgets-widgetid-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "widgetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/read-dashboard-widget-results-get-console-v1-dashboards-id-widgets-widgetid-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "widgetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | dashboard id |
| `widgetId` | string | yes | widget id |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `samplingEnabled` | boolean | no | Whether funnel sampling should be enabled for this results query. Defaults to true. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `GET /console/v1/dashboards/{id}/widgets/{widgetId}/results` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-dashboard-widget-results-get-console-v1-dashboards-id-widgets-widgetid-results.md) for the provider-specific parameters and requirements.

