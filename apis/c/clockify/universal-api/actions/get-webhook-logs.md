# Clockify: Get Webhook Logs

Retrieves logs for a webhook from Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-webhook-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-webhook-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "webhookId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-webhook-logs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "webhookId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<string> | yes |  |
| `webhookId` | string<string> | yes |  |
| `from` | date | no | Example: `2026-01-01T00:00:00Z`. |
| `sortByNewest` | boolean | no | Example: `true`. |
| `status` | list<string> | no | One of: `ALL`, `FAILED`, `SUCCEEDED`. Example: `ACTIVE`. |
| `to` | date | no | Example: `2026-01-01T00:00:00Z`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `size` | number | no | Example: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "requestBody": "string",
      "respondedAt": "2026-05-07T12:00:00.000Z",
      "statusCode": 1,
      "webhookEventStatusId": "string",
      "webhookId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `requestBody` | string |  |
| `respondedAt` | date |  |
| `statusCode` | number |  |
| `webhookEventStatusId` | string |  |
| `webhookId` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `POST workspaces/:workspaceId/webhooks/:webhookId/logs` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook-logs.md) for the provider-specific parameters and requirements.

