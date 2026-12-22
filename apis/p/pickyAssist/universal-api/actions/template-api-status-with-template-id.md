# Picky Assist: Template API Status with Template ID



```
POST https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/template-api-status-with-template-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picky Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/template-api-status-with-template-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/template-api-status-with-template-id/run', {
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
| `template_id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "footer": "string",
      "message": "string",
      "message_type": "string",
      "status": 1,
      "template_id": "string",
      "template_message": [
        {
          "language": "string",
          "message": "string"
        }
      ],
      "template_name": "Ava Chen",
      "template_status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `footer` | string |  |
| `message` | string |  |
| `message_type` | string |  |
| `status` | number |  |
| `template_id` | string |  |
| `template_message[].language` | string |  |
| `template_message[].message` | string |  |
| `template_name` | string |  |
| `template_status` | string |  |

## Native endpoint

Through the native Picky Assist API, this operation is `POST /template-status` (base URL `https://app.pickyassist.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/template-api-status-with-template-id.md) for the provider-specific parameters and requirements.

