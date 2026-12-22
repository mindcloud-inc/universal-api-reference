# Parallel Web Systems: Retrieve Monitor



```
POST https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-monitor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parallel Web Systems `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-monitor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "monitorId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-monitor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "monitorId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `monitorId` | string | yes | The Parallel monitor ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cadence": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "frequency": "string",
      "include_backfill": true,
      "last_run_at": "2026-05-07T12:00:00.000Z",
      "monitor_id": "string",
      "query": "string",
      "status": "string",
      "webhook": {
        "url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cadence` | string | Monitor cadence. |
| `created_at` | date | Monitor creation timestamp. |
| `frequency` | string | Monitor frequency. |
| `include_backfill` | boolean | Whether backfill is included. |
| `last_run_at` | date | Timestamp of the last monitor run. |
| `monitor_id` | string | Parallel monitor identifier. |
| `query` | string | Monitor search query. |
| `status` | string | Monitor status. |
| `webhook.url` | string | Webhook destination URL. |

## Native endpoint

Through the native Parallel Web Systems API, this operation is `GET /v1alpha/monitors/:monitor_id` (base URL `https://api.parallel.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-monitor.md) for the provider-specific parameters and requirements.

