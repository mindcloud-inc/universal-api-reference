# Chatvolt AI: Update Number in Whitelist

Updates a whitelist number in Chatvolt AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/agents-patch-whitelist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatvolt AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/agents-patch-whitelist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "oldWhatsappNumber": "string",
    "newWhatsappNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/agents-patch-whitelist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "oldWhatsappNumber": "string",
      "newWhatsappNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ID of the agent. |
| `oldWhatsappNumber` | string | yes | The current WhatsApp number in the whitelist. |
| `newWhatsappNumber` | string | yes | The new WhatsApp number to replace the old one. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentId": "string",
      "whatsappNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentId` | string | The ID of the agent. |
| `whatsappNumber` | string | The whitelisted WhatsApp number. |

## Native endpoint

Through the native Chatvolt AI API, this operation is `PATCH /agent-whitelist-whatsapp/{id}` (base URL `https://api.chatvolt.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/agents-patch-whitelist.md) for the provider-specific parameters and requirements.

