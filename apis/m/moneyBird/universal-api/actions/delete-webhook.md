# MoneyBird: Delete Webhook

Deletes an existing webhook from MoneyBird.

```
POST https://connect.mindcloud.co/v2/universal/apps/moneyBird/actions/delete-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoneyBird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moneyBird/actions/delete-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "administrationId": "string",
    "webhookId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moneyBird/actions/delete-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "administrationId": "string",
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
| `administrationId` | string | yes | Moneybird administration ID. |
| `webhookId` | string | yes | Moneybird webhook ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "administrationId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deactivatedAt": "2026-05-07T12:00:00.000Z",
      "enabledEvents": [
        "string"
      ],
      "id": "string",
      "lastHttpBody": "string",
      "lastHttpStatus": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `administrationId` | string |  |
| `createdAt` | date |  |
| `deactivatedAt` | date |  |
| `enabledEvents` | array<string> |  |
| `id` | string |  |
| `lastHttpBody` | string |  |
| `lastHttpStatus` | number |  |
| `updatedAt` | date |  |
| `url` | string |  |

## Native endpoint

Through the native MoneyBird API, this operation is `DELETE /:administrationId/webhooks/:webhookId.json` (base URL `https://moneybird.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-webhook.md) for the provider-specific parameters and requirements.

