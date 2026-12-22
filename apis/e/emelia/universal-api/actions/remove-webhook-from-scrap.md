# Emelia: Remove Webhook From Scrap

Deletes a webhook from a scrap in Emelia.

```
POST https://connect.mindcloud.co/v2/universal/apps/emelia/actions/remove-webhook-from-scrap/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emelia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emelia/actions/remove-webhook-from-scrap/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "webhookUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emelia/actions/remove-webhook-from-scrap/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "webhookUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Scrap identifier |
| `webhookUrl` | string | yes | Webhook URL |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "removeWebhookFromScrap": {}
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.removeWebhookFromScrap` | object |  |

## Native endpoint

Through the native Emelia API, this operation is `POST /graphql` (base URL `https://graphql.emelia.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-webhook-from-scrap.md) for the provider-specific parameters and requirements.

