# Mocean API: Get WhatsApp Template



```
POST https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/get-whatsapp-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mocean API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/get-whatsapp-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/get-whatsapp-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | The WhatsApp template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "components": [
        {}
      ],
      "id": "string",
      "language": "string",
      "name": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `components` | array<object> |  |
| `id` | string |  |
| `language` | string |  |
| `name` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Mocean API API, this operation is `GET /template/whatsapp/:templateId` (base URL `https://rest.moceanapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-whatsapp-template.md) for the provider-specific parameters and requirements.

