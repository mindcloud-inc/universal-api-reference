# Quo: Get Call By ID

Retrieves a call from Quo by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/quo/actions/get-call-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quo/actions/get-call-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "callId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quo/actions/get-call-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "callId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aiHandled": "string",
      "answeredAt": "2026-05-07T12:00:00.000Z",
      "answeredBy": "string",
      "callRoute": "string",
      "completedAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "direction": "string",
      "duration": 1,
      "forwardedFrom": "string",
      "forwardedTo": "string",
      "id": "string",
      "initiatedBy": "string",
      "participants": [
        "string"
      ],
      "phoneNumberId": "string",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aiHandled` | string |  |
| `answeredAt` | date |  |
| `answeredBy` | string |  |
| `callRoute` | string |  |
| `completedAt` | date |  |
| `createdAt` | date |  |
| `direction` | string |  |
| `duration` | number |  |
| `forwardedFrom` | string |  |
| `forwardedTo` | string |  |
| `id` | string |  |
| `initiatedBy` | string |  |
| `participants` | array<string> |  |
| `phoneNumberId` | string |  |
| `status` | string |  |
| `updatedAt` | date |  |
| `userId` | string |  |

## Native endpoint

Through the native Quo API, this operation is `GET /calls/:callId` (base URL `https://api.openphone.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-call-by-id.md) for the provider-specific parameters and requirements.

