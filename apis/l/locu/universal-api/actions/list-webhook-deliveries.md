# Locu: List Webhook Deliveries

Retrieves recent webhook deliveries from Locu.

```
POST https://connect.mindcloud.co/v2/universal/apps/locu/actions/list-webhook-deliveries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Locu `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/locu/actions/list-webhook-deliveries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/locu/actions/list-webhook-deliveries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
| `id` | string | yes | Webhook ID to list deliveries for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attemptNumber": 1,
      "completedAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "errorMessage": "string",
      "id": "string",
      "responseStatus": 1,
      "status": "string",
      "webhookId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attemptNumber` | number |  |
| `completedAt` | date |  |
| `createdAt` | date |  |
| `errorMessage` | string |  |
| `id` | string |  |
| `responseStatus` | number |  |
| `status` | string |  |
| `webhookId` | string |  |

## Native endpoint

Through the native Locu API, this operation is `GET /webhooks/:id/deliveries` (base URL `https://api.locu.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-webhook-deliveries.md) for the provider-specific parameters and requirements.

