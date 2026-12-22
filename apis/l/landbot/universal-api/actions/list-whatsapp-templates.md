# Landbot: List WhatsApp Templates

Retrieves WhatsApp templates from Landbot.

```
POST https://connect.mindcloud.co/v2/universal/apps/landbot/actions/list-whatsapp-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Landbot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landbot/actions/list-whatsapp-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/landbot/actions/list-whatsapp-templates/run', {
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
| `channelId` | number | no | Optional channel ID filter to avoid duplicate templates. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true,
      "templates": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean |  |
| `templates[]` | array<string> |  |

## Native endpoint

Through the native Landbot API, this operation is `GET /v1/channels/whatsapp/templates/` (base URL `https://api.landbot.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-whatsapp-templates.md) for the provider-specific parameters and requirements.

