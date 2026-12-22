# Topia: Get Webhook



```
POST https://connect.mindcloud.co/v2/universal/apps/topia/actions/get-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Topia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topia/actions/get-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urlSlug": "https://example.com",
    "webhookId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/topia/actions/get-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urlSlug": "https://example.com",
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
| `urlSlug` | string | yes | Topia world URL slug. |
| `webhookId` | string | yes | Identifier for the webhook. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "assetId": "string",
      "dateAdded": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "isUniqueOnly": true,
      "title": "string",
      "type": "string",
      "url": "https://example.com",
      "urlSlug": "https://example.com",
      "webhookId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `assetId` | string |  |
| `dateAdded` | date |  |
| `description` | string |  |
| `isUniqueOnly` | boolean |  |
| `title` | string |  |
| `type` | string |  |
| `url` | string |  |
| `urlSlug` | string |  |
| `webhookId` | string |  |

## Native endpoint

Through the native Topia API, this operation is `GET /v1/world/:urlSlug/webhooks/:webhookId` (base URL `https://api.topia.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook.md) for the provider-specific parameters and requirements.

