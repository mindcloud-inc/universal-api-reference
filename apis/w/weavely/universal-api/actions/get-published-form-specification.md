# Weavely: Get Published Form Specification

Retrieves a published form specification from Weavely.

```
POST https://connect.mindcloud.co/v2/universal/apps/weavely/actions/get-published-form-specification/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weavely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weavely/actions/get-published-form-specification/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weavely/actions/get-published-form-specification/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The unique identifier of the published form. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calculatedValues": [
        {}
      ],
      "eventTriggers": [
        {}
      ],
      "formJSON": {},
      "i18n": {},
      "id": "string",
      "logicRules": [
        {}
      ],
      "name": "Ava Chen",
      "pageAttributes": {},
      "plan": "string",
      "settings": {},
      "themeJSON": {},
      "variables": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calculatedValues` | array<object> | Calculated field values. |
| `eventTriggers` | array<object> | Event-based triggers. |
| `formJSON` | object | Complete form structure with all pages and elements. |
| `i18n` | object | Internationalization settings. |
| `id` | string | The form unique identifier. |
| `logicRules` | array<object> | Conditional logic rules. |
| `name` | string | The form display name. |
| `pageAttributes` | object | Page metadata and SEO attributes. |
| `plan` | string | The Weavely plan tier. |
| `settings` | object | Form settings. |
| `themeJSON` | object | Theme configuration. |
| `variables` | array<object> | Auto-generated variables for input fields. |

## Native endpoint

Through the native Weavely API, this operation is `GET https://api.weavely.ai/forms/:id/client` (base URL `https://api.weavely.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-published-form-specification.md) for the provider-specific parameters and requirements.

