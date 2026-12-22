# Zeplin: Update Styleguide Webhook

Updates an existing styleguide webhook in Zeplin.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/update-styleguide-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zeplin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/update-styleguide-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "styleguideId": "string",
    "webhookId": "string",
    "url": "https://example.com",
    "name": "Ava Chen",
    "secret": "string",
    "status": "string",
    "events[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/update-styleguide-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "styleguideId": "string",
      "webhookId": "string",
      "url": "https://example.com",
      "name": "Ava Chen",
      "secret": "string",
      "status": "string",
      "events[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `styleguideId` | string | yes | Styleguide id |
| `webhookId` | string | yes | Webhook id |
| `url` | string | yes | The URL of the webhook |
| `name` | string | yes | The name of the webhook |
| `secret` | string | yes | The secret to be used to generate signatures for webhook requests |
| `status` | string | yes | The status of the webhook |
| `events[]` | array<string> | yes | The events of the webhook |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Zeplin API returns.

## Native endpoint

Through the native Zeplin API, this operation is `PATCH /styleguides/{styleguide_id}/webhooks/{webhook_id}` (base URL `https://api.zeplin.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-styleguide-webhook.md) for the provider-specific parameters and requirements.

