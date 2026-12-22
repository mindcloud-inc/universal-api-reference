# Zixflow: Get WhatsApp Template Variables

Retrieves WhatsApp template variables from Zixflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/zixflow/actions/get-whatsapp-template-variables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zixflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zixflow/actions/get-whatsapp-template-variables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneId": "string",
    "templateName": "Ava Chen",
    "language": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zixflow/actions/get-whatsapp-template-variables/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneId": "string",
      "templateName": "Ava Chen",
      "language": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phoneId` | string | yes | WhatsApp sender phone identifier from Zixflow WhatsApp Settings. |
| `templateName` | string | yes | WhatsApp template name, for example welcome_message. |
| `language` | string | yes | Template language code, for example en. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        "string"
      ],
      "message": "string",
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array | Template variable rows returned by Zixflow. |
| `message` | string | Provider success or error message. |
| `status` | boolean | Whether the WhatsApp template-variable request succeeded. |

## Native endpoint

Through the native Zixflow API, this operation is `GET /campaign/whatsapp/variable-keys` (base URL `https://api.zixflow.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-whatsapp-template-variables.md) for the provider-specific parameters and requirements.

