# LLMWhisperer: Get Webhook Details

Retrieves a webhook endpoint from LLMWhisperer by name.

```
POST https://connect.mindcloud.co/v2/universal/apps/lLMWhisperer/actions/get-webhook-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LLMWhisperer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMWhisperer/actions/get-webhook-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webhookName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lLMWhisperer/actions/get-webhook-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webhookName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookName` | string | yes | Webhook name to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "auth_token": "string",
      "url": "https://example.com",
      "webhook_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auth_token` | string |  |
| `url` | string |  |
| `webhook_name` | string |  |

## Native endpoint

Through the native LLMWhisperer API, this operation is `GET /whisper-manage-callback` (base URL `https://llmwhisperer-api.us-central.unstract.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook-details.md) for the provider-specific parameters and requirements.

