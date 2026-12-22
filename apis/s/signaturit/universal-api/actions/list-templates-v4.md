# Signaturit: List Templates V4

Retrieves templates from Signaturit V4 API.

```
POST https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/list-templates-v4/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Signaturit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/list-templates-v4/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/list-templates-v4/run', {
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
| `limit` | number | no | Max number of templates to retrieve. Default: `10`. Example: `10`. |
| `page` | number | no | Results page number. Default: `1`. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "id": "string",
      "name": "Ava Chen",
      "widgets": [
        {
          "created_at": "string",
          "default_value": "string",
          "editable": true,
          "id": "string",
          "key": "string",
          "left": 1,
          "name": "Ava Chen",
          "page": 1,
          "required": true,
          "top": 1,
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `id` | string |  |
| `name` | string |  |
| `widgets[].created_at` | string |  |
| `widgets[].default_value` | string |  |
| `widgets[].editable` | boolean |  |
| `widgets[].id` | string |  |
| `widgets[].key` | string |  |
| `widgets[].left` | number |  |
| `widgets[].name` | string |  |
| `widgets[].page` | number |  |
| `widgets[].required` | boolean |  |
| `widgets[].top` | number |  |
| `widgets[].type` | string |  |

## Native endpoint

Through the native Signaturit API, this operation is `GET https://api.sandbox.signaturit.com/v4/templates` (base URL `https://api.sandbox.signaturit.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates-v4.md) for the provider-specific parameters and requirements.

