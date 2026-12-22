# Paperless: Get Template



```
POST https://connect.mindcloud.co/v2/universal/apps/paperless/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paperless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperless/actions/get-template/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paperless/actions/get-template/run', {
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
| `id` | number | yes | The Paperless template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content_locale_settings": [
        {}
      ],
      "created_at": "string",
      "creator_id": 1,
      "delegation_allowed": true,
      "description": "string",
      "forwarding_allowed": true,
      "has_inputs": true,
      "id": 1,
      "localized_attributes": {},
      "name": "Ava Chen",
      "original_content_locale": "string",
      "page_count": 1,
      "participant_completed_redirect_url": "https://example.com",
      "participation_flow_id": 1,
      "reminder_settings": {},
      "rendering_locale": "string",
      "settings": {},
      "styles": {},
      "updated_at": "string",
      "usage_count": 1,
      "workspace_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content_locale_settings` | array<object> |  |
| `created_at` | string |  |
| `creator_id` | number |  |
| `delegation_allowed` | boolean |  |
| `description` | string |  |
| `forwarding_allowed` | boolean |  |
| `has_inputs` | boolean |  |
| `id` | number |  |
| `localized_attributes` | object |  |
| `name` | string |  |
| `original_content_locale` | string |  |
| `page_count` | number |  |
| `participant_completed_redirect_url` | string |  |
| `participation_flow_id` | number |  |
| `reminder_settings` | object |  |
| `rendering_locale` | string |  |
| `settings` | object |  |
| `styles` | object |  |
| `updated_at` | string |  |
| `usage_count` | number |  |
| `workspace_id` | number |  |

## Native endpoint

Through the native Paperless API, this operation is `GET /templates/:id` (base URL `https://app.paperless.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

