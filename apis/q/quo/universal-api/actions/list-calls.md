# Quo: List Calls

Retrieves all existing calls from Quo.

```
POST https://connect.mindcloud.co/v2/universal/apps/quo/actions/list-calls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quo/actions/list-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "participants[]": [
      "string"
    ],
    "phoneNumberId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quo/actions/list-calls/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "participants[]": ["string"],
      "phoneNumberId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `createdAfter` | date | no |  |
| `createdBefore` | date | no |  |
| `participants[]` | array<string> | yes |  |
| `phoneNumberId` | string | yes |  |
| `userId` | string | no |  |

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

Through the native Quo API, this operation is `GET /calls` (base URL `https://api.openphone.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-calls.md) for the provider-specific parameters and requirements.

