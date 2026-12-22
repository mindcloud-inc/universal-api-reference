# WaiverForever: Get Template Prefill Schema

Retrieves a template prefill schema from WaiverForever.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-template-prefill-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverForever `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-template-prefill-schema/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-template-prefill-schema/run', {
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
| `templateId` | string | yes | WaiverForever template identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$id": "string",
      "$schema": "string",
      "additionalProperties": true,
      "properties": {},
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$id` | string | Schema identifier URL. |
| `$schema` | string | JSON Schema spec URL. |
| `additionalProperties` | boolean | Whether extra properties are allowed. |
| `properties` | object | Prefillable properties. |
| `title` | string | Schema title. |
| `type` | string | Top-level schema type. |

## Native endpoint

Through the native WaiverForever API, this operation is `GET /openapi/v2/template/:template_id/prefill/schema` (base URL `https://api.waiverforever.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-prefill-schema.md) for the provider-specific parameters and requirements.

