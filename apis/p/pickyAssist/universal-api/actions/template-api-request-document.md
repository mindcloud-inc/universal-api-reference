# Picky Assist: Template API Request - Document



```
POST https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/template-api-request-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picky Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/template-api-request-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "message_type": 1,
    "category": 1,
    "header": "string",
    "footer": "string",
    "messages[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/template-api-request-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "message_type": 1,
      "category": 1,
      "header": "string",
      "footer": "string",
      "messages[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `message_type` | number | yes |  |
| `category` | number | yes |  |
| `header` | string | yes |  |
| `footer` | string | yes |  |
| `messages[]` | array<object> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "status": 1,
      "template_id": "string",
      "template_status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `status` | number |  |
| `template_id` | string |  |
| `template_status` | number |  |

## Native endpoint

Through the native Picky Assist API, this operation is `POST /template-request` (base URL `https://app.pickyassist.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/template-api-request-document.md) for the provider-specific parameters and requirements.

