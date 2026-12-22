# Hookdeck: Get Request

Retrieves a request from Hookdeck.

```
POST https://connect.mindcloud.co/v2/universal/apps/hookdeck/actions/get-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hookdeck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hookdeck/actions/get-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hookdeck/actions/get-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Hookdeck request ID from the `id` path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cli_events_count": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "data": {},
      "events_count": 1,
      "id": "string",
      "ignored_count": 1,
      "ingested_at": "2026-05-07T12:00:00.000Z",
      "original_event_data_id": "string",
      "rejection_cause": "string",
      "source_id": "string",
      "team_id": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "verified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cli_events_count` | number |  |
| `created_at` | date |  |
| `data` | object |  |
| `events_count` | number |  |
| `id` | string |  |
| `ignored_count` | number |  |
| `ingested_at` | date |  |
| `original_event_data_id` | string |  |
| `rejection_cause` | string |  |
| `source_id` | string |  |
| `team_id` | string |  |
| `updated_at` | date |  |
| `verified` | boolean |  |

## Native endpoint

Through the native Hookdeck API, this operation is `GET /requests/:id` (base URL `https://api.hookdeck.com/2025-07-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-request.md) for the provider-specific parameters and requirements.

