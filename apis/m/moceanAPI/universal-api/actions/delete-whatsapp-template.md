# Mocean API: Delete WhatsApp Template



```
POST https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/delete-whatsapp-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mocean API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/delete-whatsapp-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/delete-whatsapp-template/run', {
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
| `name` | string | no | Template name to delete. |
| `templateId` | string | no | Optional WhatsApp template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string |  |
| `message` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Mocean API API, this operation is `DELETE /template/whatsapp/message_templates` (base URL `https://rest.moceanapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-whatsapp-template.md) for the provider-specific parameters and requirements.

