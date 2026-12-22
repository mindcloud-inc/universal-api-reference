# Teletype App: Update Public API Settings

Updates public API settings in Teletype App.

```
POST https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/update-public-api-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teletype App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/update-public-api-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/update-public-api-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `apiWebhook` | string | no | Webhook URL to store in the Teletype project public API settings. |
| `activeWebhooks[]` | array<string> | no | Webhook event names to enable for the Teletype project public API settings. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | boolean | Boolean result returned by Teletype after updating public API settings. |

## Native endpoint

Through the native Teletype App API, this operation is `POST /project/update-public-api` (base URL `https://api.teletype.app/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-public-api-settings.md) for the provider-specific parameters and requirements.

