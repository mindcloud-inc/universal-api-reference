# NobelSMS: Get SMS Template

Retrieves an SMS template from NobelSMS by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/get-sms-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NobelSMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/get-sms-template/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/get-sms-template/run', {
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
| `id` | number | yes | Template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action_url": "https://example.com",
      "button_text": "string",
      "content": "string",
      "created": "string",
      "id": 1,
      "im_content": "string",
      "image_url": "https://example.com",
      "name": "Ava Chen",
      "sender_id": "string",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action_url` | string |  |
| `button_text` | string |  |
| `content` | string |  |
| `created` | string |  |
| `id` | number |  |
| `im_content` | string |  |
| `image_url` | string |  |
| `name` | string |  |
| `sender_id` | string |  |
| `updated` | string |  |

## Native endpoint

Through the native NobelSMS API, this operation is `GET /sms_template/:id` (base URL `https://api.nobelsms.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sms-template.md) for the provider-specific parameters and requirements.

