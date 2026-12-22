# AppFit: Track Metric Event

Creates a metric event in AppFit.

```
POST https://connect.mindcloud.co/v2/universal/apps/appFit/actions/track-metric-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AppFit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appFit/actions/track-metric-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "occurredAt": "2026-05-07T12:00:00.000Z",
    "payload": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appFit/actions/track-metric-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "occurredAt": "2026-05-07T12:00:00.000Z",
      "payload": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `occurredAt` | date | yes | ISO-8601 timestamp for when the metric event occurred. |
| `payload` | object | yes | AppFit event payload object. Include sourceEventId, eventName, origin, optional userId or anonymousId, properties, and optional systemProperties. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AppFit API returns.

## Native endpoint

Through the native AppFit API, this operation is `POST /metric-events` (base URL `https://api.appfit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-metric-event.md) for the provider-specific parameters and requirements.

