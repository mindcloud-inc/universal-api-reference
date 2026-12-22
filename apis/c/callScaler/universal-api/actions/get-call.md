# CallScaler: Get Call

Retrieves a call from CallScaler.

```
POST https://connect.mindcloud.co/v2/universal/apps/callScaler/actions/get-call/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallScaler `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callScaler/actions/get-call/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callScaler/actions/get-call/run', {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ai_category": "string",
      "ai_score": 1,
      "call_flow_name": "Ava Chen",
      "caller_name": "Ava Chen",
      "caller_number": "string",
      "cost_cents": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "destination_number": "string",
      "direction": "string",
      "duration_seconds": 1,
      "has_transcription": true,
      "id": "string",
      "qualification_reason": "string",
      "qualified_ai": true,
      "recording_url": "https://example.com",
      "source": "string",
      "status": "string",
      "summary": "string",
      "tracking_number": "string",
      "transcription": "string",
      "value_cents": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ai_category` | string | AI category. |
| `ai_score` | number | AI quality score. |
| `call_flow_name` | string | Call flow name. |
| `caller_name` | string | Caller name. |
| `caller_number` | string | Caller phone number. |
| `cost_cents` | number | Call cost in cents. |
| `created_at` | date | Call creation timestamp. |
| `destination_number` | string | Forwarding destination number. |
| `direction` | string | Call direction. |
| `duration_seconds` | number | Call duration in seconds. |
| `has_transcription` | boolean | Whether transcription exists. |
| `id` | string | Unique call ID. |
| `qualification_reason` | string | AI qualification reason. |
| `qualified_ai` | boolean | Whether AI marked the call qualified. |
| `recording_url` | string | Recording URL when available. |
| `source` | string | Traffic source. |
| `status` | string | Call status. |
| `summary` | string | AI generated summary when available. |
| `tracking_number` | string | CallScaler tracking number. |
| `transcription` | string | Full transcription when included. |
| `value_cents` | number | Assigned call value in cents. |

## Native endpoint

Through the native CallScaler API, this operation is `GET /calls/:id` (base URL `https://callscaler.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-call.md) for the provider-specific parameters and requirements.

