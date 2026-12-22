# Parallel Web Systems: Stream FindAll Events



```
POST https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/stream-find-all-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parallel Web Systems `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/stream-find-all-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "findallId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/stream-find-all-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "findallId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `findallId` | string | yes | The Parallel FindAll run ID. |
| `lastEventId` | string | no | Resume streaming after this event ID. |
| `timeout` | number | no | Long-poll timeout in seconds. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "candidate_id": "string",
        "match_status": "string",
        "name": "Ava Chen",
        "url": "https://example.com"
      },
      "event_id": "string",
      "timestamp": "2026-05-07T12:00:00.000Z",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.candidate_id` | string | Candidate identifier. |
| `data.match_status` | string | Candidate match status. |
| `data.name` | string | Candidate name. |
| `data.url` | string | Candidate URL. |
| `event_id` | string | Event identifier. |
| `timestamp` | date | Event timestamp. |
| `type` | string | Event type. |

## Native endpoint

Through the native Parallel Web Systems API, this operation is `GET /v1beta/findall/runs/:findall_id/events` (base URL `https://api.parallel.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/stream-find-all-events.md) for the provider-specific parameters and requirements.

