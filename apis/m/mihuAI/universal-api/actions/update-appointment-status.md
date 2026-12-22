# Mihu AI: Update Appointment Status



```
POST https://connect.mindcloud.co/v2/universal/apps/mihuAI/actions/update-appointment-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mihu AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mihuAI/actions/update-appointment-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "status": "string",
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mihuAI/actions/update-appointment-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "status": "string",
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | yes |  |
| `uuid` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactUuid": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "endTime": "2026-05-07T12:00:00.000Z",
      "notes": "string",
      "scheduleUuid": "string",
      "startTime": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactUuid` | string |  |
| `createdAt` | date |  |
| `description` | string |  |
| `endTime` | date |  |
| `notes` | string |  |
| `scheduleUuid` | string |  |
| `startTime` | date |  |
| `status` | string |  |
| `title` | string |  |
| `updatedAt` | date |  |
| `uuid` | string |  |

## Native endpoint

Through the native Mihu AI API, this operation is `POST /api/v1/appointments/:uuid/status` (base URL `https://{{credentials.subdomain}}.mindhunters.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-appointment-status.md) for the provider-specific parameters and requirements.

