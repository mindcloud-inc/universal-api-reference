# Stripo: Export Template as HTML

Exports a template as an HTML file from Stripo.

```
POST https://connect.mindcloud.co/v2/universal/apps/stripo/actions/export-template-as-html/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripo/actions/export-template-as-html/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripo/actions/export-template-as-html/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The template ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `asAmp` | boolean | no | Return AMPHTML code. |
| `includeTranslationVersions` | boolean | no | Include translated versions in the export. |
| `minimize` | boolean | no | Compress the template output. |
| `setImageSizes` | boolean | no | Enable bidimensional image sizes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "file": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `file` | string | Exported template HTML file content returned by Stripo. |

## Native endpoint

Through the native Stripo API, this operation is `GET /export/html/templates/:id` (base URL `https://my.stripo.email/emailgeneration/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-template-as-html.md) for the provider-specific parameters and requirements.

