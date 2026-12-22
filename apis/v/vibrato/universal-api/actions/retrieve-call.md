# Vibrato: Retrieve call

Retrieves a specific call from Vibrato.

```
POST https://connect.mindcloud.co/v2/universal/apps/vibrato/actions/retrieve-call/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vibrato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vibrato/actions/retrieve-call/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vibrato/actions/retrieve-call/run', {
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
| `id` | string | yes | ID of the call. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "api_idempotency_key": "string",
      "completed_at": "2026-05-07T12:00:00.000Z",
      "country_code": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "duration": 1,
      "id": 1,
      "labels": [
        "string"
      ],
      "language_name": "Ava Chen",
      "locale": "string",
      "locale_name": "Ava Chen",
      "phone_number": "string",
      "prompt": "string",
      "recording_url": "https://example.com",
      "started_at": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "succeeded": true,
      "summary": "string",
      "tags": [
        "string"
      ],
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_idempotency_key` | string |  |
| `completed_at` | date |  |
| `country_code` | string |  |
| `created_at` | date |  |
| `duration` | number |  |
| `id` | number |  |
| `labels` | array<string> |  |
| `language_name` | string |  |
| `locale` | string |  |
| `locale_name` | string |  |
| `phone_number` | string |  |
| `prompt` | string |  |
| `recording_url` | string |  |
| `started_at` | date |  |
| `status` | string |  |
| `succeeded` | boolean |  |
| `summary` | string |  |
| `tags` | array<string> |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Vibrato API, this operation is `GET /calls/{id}/` (base URL `https://api.getvibrato.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-call.md) for the provider-specific parameters and requirements.

