# Evenium: Import Guests

Imports guests into Evenium.

```
POST https://connect.mindcloud.co/v2/universal/apps/evenium/actions/import-guests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evenium `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evenium/actions/import-guests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evenium/actions/import-guests/run', {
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
| `eventId` | string | no | The Evenium event ID. |
| `guests` | string | no | Guests payload for bulk import. |
| `mode` | string | no | Import mode. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": 1,
      "error": 1,
      "messages": [
        {}
      ],
      "processed": 1,
      "status": "string",
      "warning": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | number | Number of created records. |
| `error` | number | Number of error records. |
| `messages` | array<object> | Per-record import messages. |
| `processed` | number | Number of processed records. |
| `status` | string | Overall import status. |
| `warning` | number | Number of warning records. |

## Native endpoint

Through the native Evenium API, this operation is `PUT /events/:eventId/guests` (base URL `https://evenium.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/import-guests.md) for the provider-specific parameters and requirements.

