# Bulldog-WP: Get webhook logs

Retrieves webhook logs from Bulldog-WP.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-webhook-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bulldog-WP `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-webhook-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webhookId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-webhook-logs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webhookId": "string"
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
| `webhookId` | string | yes | Webhook endpoint ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "code": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deviceId": "string",
      "event": "string",
      "id": "string",
      "message": "string",
      "objectEvent": "string",
      "objectId": "string",
      "objectType": "string",
      "responseTime": 1,
      "webhook": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body` | string |  |
| `code` | string |  |
| `createdAt` | date |  |
| `deviceId` | string |  |
| `event` | string |  |
| `id` | string |  |
| `message` | string |  |
| `objectEvent` | string |  |
| `objectId` | string |  |
| `objectType` | string |  |
| `responseTime` | number |  |
| `webhook` | object |  |

## Native endpoint

Through the native Bulldog-WP API, this operation is `GET /webhooks/{webhookId}/logs` (base URL `https://api.bulldog-wp.co.il/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-webhook-logs.md) for the provider-specific parameters and requirements.

