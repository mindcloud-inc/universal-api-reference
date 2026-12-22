# Templated: List Template Renders

Retrieves renders for a template in Templated.

```
POST https://connect.mindcloud.co/v2/universal/apps/templated/actions/list-template-renders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Templated `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/templated/actions/list-template-renders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/templated/actions/list-template-renders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | The template id that you want to retrieve the renders. |
| `externalId` | string | no | Filter renders by external ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "externalId": "string",
      "format": "string",
      "height": 1,
      "id": "string",
      "name": "Ava Chen",
      "page": "string",
      "payload": "string",
      "render_url": "https://example.com",
      "status": "string",
      "templateId": "string",
      "templateName": "Ava Chen",
      "url": "https://example.com",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `externalId` | string |  |
| `format` | string |  |
| `height` | number |  |
| `id` | string |  |
| `name` | string |  |
| `page` | string |  |
| `payload` | string |  |
| `render_url` | string |  |
| `status` | string |  |
| `templateId` | string |  |
| `templateName` | string |  |
| `url` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Templated API, this operation is `GET /v1/template/:id/renders` (base URL `https://api.templated.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-template-renders.md) for the provider-specific parameters and requirements.

