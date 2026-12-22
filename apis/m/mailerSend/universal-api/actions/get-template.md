# MailerSend: Get Template



```
POST https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-template/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/get-template/run', {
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
| `templateId` | string | yes | ID of the MailerSend template. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": {},
      "createdAt": "string",
      "domain": {},
      "id": "string",
      "imagePath": "string",
      "name": "Ava Chen",
      "personalization": {},
      "templateStats": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | object | Template category metadata. |
| `createdAt` | string | Template creation timestamp. |
| `domain` | object | Domain metadata linked to the template. |
| `id` | string | MailerSend template ID. |
| `imagePath` | string | Preview image URL for the template. |
| `name` | string | Template display name. |
| `personalization` | object | Template personalization defaults. |
| `templateStats` | object | Usage statistics for the template. |
| `type` | string | Template type. |

## Native endpoint

Through the native MailerSend API, this operation is `GET /templates/:template_id` (base URL `https://api.mailersend.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

