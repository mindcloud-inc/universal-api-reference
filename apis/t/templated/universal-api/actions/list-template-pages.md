# Templated: List Template Pages

Retrieves pages for a template in Templated.

```
POST https://connect.mindcloud.co/v2/universal/apps/templated/actions/list-template-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Templated `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/templated/actions/list-template-pages/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/templated/actions/list-template-pages/run', {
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
| `templateId` | string | yes | The template id of the template that you want to retrieve the pages. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "layers": {},
      "page": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `layers` | object |  |
| `page` | string |  |

## Native endpoint

Through the native Templated API, this operation is `GET /v1/template/:id/pages` (base URL `https://api.templated.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-template-pages.md) for the provider-specific parameters and requirements.

