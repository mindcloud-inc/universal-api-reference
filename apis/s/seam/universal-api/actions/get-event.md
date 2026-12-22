# Seam: Get Event

Retrieves an event from Seam.

```
POST https://connect.mindcloud.co/v2/universal/apps/seam/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seam/actions/get-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seam/actions/get-event/run', {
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
| `deviceId` | string | no | Unique identifier for the device that triggered the event that you want to get. |
| `eventId` | string | no | Unique identifier for the event that you want to get. |
| `eventType` | string | no | Type of the event that you want to get. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connectedAccountCustomMetadata": {},
      "connectedAccountId": "string",
      "connectWebviewId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deviceCustomMetadata": {},
      "deviceId": "string",
      "eventDescription": "string",
      "eventId": "string",
      "eventType": "string",
      "occurredAt": "2026-05-07T12:00:00.000Z",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connectedAccountCustomMetadata` | object |  |
| `connectedAccountId` | string |  |
| `connectWebviewId` | string |  |
| `createdAt` | date |  |
| `deviceCustomMetadata` | object |  |
| `deviceId` | string |  |
| `eventDescription` | string |  |
| `eventId` | string |  |
| `eventType` | string |  |
| `occurredAt` | date |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Seam API, this operation is `POST /events/get` (base URL `https://connect.getseam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

