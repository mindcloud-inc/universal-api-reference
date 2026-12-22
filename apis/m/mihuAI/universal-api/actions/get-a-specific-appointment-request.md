# Mihu AI: Get a Specific Appointment Request



```
POST https://connect.mindcloud.co/v2/universal/apps/mihuAI/actions/get-a-specific-appointment-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mihu AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mihuAI/actions/get-a-specific-appointment-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mihuAI/actions/get-a-specific-appointment-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `uuid` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appointment": {},
      "approvalNote": "string",
      "approvedAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "endTime": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "notes": "string",
      "rejectedAt": "2026-05-07T12:00:00.000Z",
      "rejectionReason": "string",
      "startTime": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "title": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appointment` | object |  |
| `approvalNote` | string |  |
| `approvedAt` | date |  |
| `description` | string |  |
| `endTime` | date |  |
| `id` | number |  |
| `notes` | string |  |
| `rejectedAt` | date |  |
| `rejectionReason` | string |  |
| `startTime` | date |  |
| `status` | string |  |
| `title` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Mihu AI API, this operation is `GET /api/v1/appointment-requests/:uuid` (base URL `https://{{credentials.subdomain}}.mindhunters.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-specific-appointment-request.md) for the provider-specific parameters and requirements.

