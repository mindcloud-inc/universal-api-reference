# Localazy: Update Webhooks Configuration

Updates webhook endpoints for a Localazy project.

```
POST https://connect.mindcloud.co/v2/universal/apps/localazy/actions/update-webhooks-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Localazy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/localazy/actions/update-webhooks-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "items[]": [
      {}
    ],
    "items[].enabled": true,
    "items[].url": "https://example.com",
    "items[].events[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/localazy/actions/update-webhooks-configuration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "items[]": [{}],
      "items[].enabled": true,
      "items[].url": "https://example.com",
      "items[].events[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Localazy project identifier or slug. |
| `items[]` | array<object> | yes | Webhook definitions to store for the project. |
| `items[].enabled` | boolean | yes | Whether the webhook is enabled. |
| `items[].customId` | string | no | Custom identifier sent with webhook deliveries. |
| `items[].description` | string | no | Webhook description. |
| `items[].url` | string | yes | Destination URL for webhook deliveries. |
| `items[].events[]` | array<string> | yes | Webhook event identifiers to subscribe to. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | boolean | Whether the webhook configuration was saved successfully. |

## Native endpoint

Through the native Localazy API, this operation is `POST /projects/:projectId/webhooks` (base URL `https://api.localazy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-webhooks-configuration.md) for the provider-specific parameters and requirements.

