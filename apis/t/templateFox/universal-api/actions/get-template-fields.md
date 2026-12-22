# TemplateFox: Get Template Fields

Retrieves template fields from TemplateFox.

```
POST https://connect.mindcloud.co/v2/universal/apps/templateFox/actions/get-template-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TemplateFox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/templateFox/actions/get-template-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "HMQywVpZxqAM"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/templateFox/actions/get-template-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "HMQywVpZxqAM"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | Template short ID (12 characters). Example: `HMQywVpZxqAM`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "helpText": "string",
      "key": "string",
      "label": "string",
      "required": true,
      "spec": [
        {}
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `helpText` | string |  |
| `key` | string |  |
| `label` | string |  |
| `required` | boolean |  |
| `spec` | array<object> |  |
| `type` | string |  |

## Native endpoint

Through the native TemplateFox API, this operation is `GET /v1/templates/{{template_id}}/fields` (base URL `https://api.templatefox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-fields.md) for the provider-specific parameters and requirements.

