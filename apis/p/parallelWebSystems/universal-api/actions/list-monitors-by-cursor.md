# Parallel Web Systems: List Monitors By Cursor



```
POST https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/list-monitors-by-cursor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parallel Web Systems `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/list-monitors-by-cursor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/list-monitors-by-cursor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Opaque pagination cursor returned by a previous list response. |
| `limit` | number | no | Maximum number of monitors to return. Default: `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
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
      },
      "next_cursor": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.cadence` | string | Monitor cadence. |
| `data.created_at` | date | Monitor creation timestamp. |
| `data.frequency` | string | Monitor frequency. |
| `data.include_backfill` | boolean | Whether backfill is included. |
| `data.last_run_at` | date | Timestamp of the last monitor run. |
| `data.monitor_id` | string | Parallel monitor identifier. |
| `data.query` | string | Monitor search query. |
| `data.status` | string | Monitor status. |
| `data.webhook.url` | string | Webhook destination URL. |
| `next_cursor` | string | Opaque pagination cursor for the next page. |

## Native endpoint

Through the native Parallel Web Systems API, this operation is `GET /v1alpha/monitors/list` (base URL `https://api.parallel.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-monitors-by-cursor.md) for the provider-specific parameters and requirements.

