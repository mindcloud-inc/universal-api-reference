# Paperless: Update Webhook



```
POST https://connect.mindcloud.co/v2/universal/apps/paperless/actions/update-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paperless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperless/actions/update-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "events[]": [
      "string"
    ],
    "hookUrl": "https://example.com",
    "id": 1,
    "oauthApplicationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paperless/actions/update-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "events[]": ["string"],
      "hookUrl": "https://example.com",
      "id": 1,
      "oauthApplicationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `events[]` | array<string> | yes | The Paperless document events to subscribe to. Accepts multiple values as an array. |
| `hookUrl` | string | yes | The HTTPS endpoint that should receive Paperless webhook deliveries. |
| `id` | number | yes | The Paperless webhook ID. |
| `oauthApplicationId` | number | yes | The Paperless integration or OAuth application ID that owns the webhook. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "events": [
        "string"
      ],
      "hook_url": "https://example.com",
      "id": 1,
      "oauth_application_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `events` | array<string> |  |
| `hook_url` | string |  |
| `id` | number |  |
| `oauth_application_id` | number |  |

## Native endpoint

Through the native Paperless API, this operation is `PATCH /webhooks/:id` (base URL `https://app.paperless.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-webhook.md) for the provider-specific parameters and requirements.

