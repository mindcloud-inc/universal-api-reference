# DocumentPro: Update Workflow

Updates an existing workflow in DocumentPro.

```
POST https://connect.mindcloud.co/v2/universal/apps/documentPro/actions/update-workflow/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocumentPro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentPro/actions/update-workflow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "template_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentPro/actions/update-workflow/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "template_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parser_config` | object | no | Updated parser configuration object. |
| `template_id` | string | yes | The workflow template_id. |
| `template_schema` | object | no | Updated template schema object. |
| `template_title` | string | no | Updated workflow title. |
| `template_type` | string | no | Updated workflow type. |
| `webhook_url` | string | no | Updated webhook URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "email_id": "ava@example.com",
      "parser_config": {},
      "template_id": "string",
      "template_schema": {},
      "template_title": "string",
      "template_type": "string",
      "user_id": "string",
      "version": 1,
      "webhook_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `email_id` | string |  |
| `parser_config` | object |  |
| `template_id` | string |  |
| `template_schema` | object |  |
| `template_title` | string |  |
| `template_type` | string |  |
| `user_id` | string |  |
| `version` | number |  |
| `webhook_url` | string |  |

## Native endpoint

Through the native DocumentPro API, this operation is `PUT /v1/templates/:template_id` (base URL `https://api.documentpro.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-workflow.md) for the provider-specific parameters and requirements.

