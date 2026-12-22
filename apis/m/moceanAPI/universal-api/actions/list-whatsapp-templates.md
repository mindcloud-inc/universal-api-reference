# Mocean API: List WhatsApp Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/list-whatsapp-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mocean API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/list-whatsapp-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/list-whatsapp-templates/run', {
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
| `category` | string | no | Optional template category filter. |
| `language` | string | no | Optional template language filter. |
| `limit` | string | no | Maximum number of templates to return. |
| `name` | string | no | Optional template name filter. |
| `status` | string | no | Optional template review status filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "category": "string",
          "id": "string",
          "language": "string",
          "name": "Ava Chen",
          "status": "string"
        }
      ],
      "paging": {
        "cursors": {
          "after": "string",
          "before": "string"
        },
        "next": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[].category` | string |  |
| `data[].id` | string |  |
| `data[].language` | string |  |
| `data[].name` | string |  |
| `data[].status` | string |  |
| `paging` | object |  |
| `paging.cursors` | object |  |
| `paging.cursors.after` | string |  |
| `paging.cursors.before` | string |  |
| `paging.next` | string |  |

## Native endpoint

Through the native Mocean API API, this operation is `GET /template/whatsapp/message_templates` (base URL `https://rest.moceanapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-whatsapp-templates.md) for the provider-specific parameters and requirements.

