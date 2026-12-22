# MailoPost: Submit Email Template For Moderation

Submits an email template for moderation in MailoPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/submit-email-template-for-moderation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailoPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/submit-email-template-for-moderation/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/submit-email-template-for-moderation/run', {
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
| `templateId` | string | yes | MailoPost template identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "from_email": "ava@example.com",
      "from_name": "Ava Chen",
      "html": true,
      "id": 1,
      "name": "Ava Chen",
      "preset_params": [
        "string"
      ],
      "state": "string",
      "subject": "string",
      "text": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `from_email` | string |  |
| `from_name` | string |  |
| `html` | boolean |  |
| `id` | number |  |
| `name` | string |  |
| `preset_params[]` | string |  |
| `state` | string |  |
| `subject` | string |  |
| `text` | boolean |  |

## Native endpoint

Through the native MailoPost API, this operation is `PATCH /email/templates/:template_id/to_pending` (base URL `https://api.mailopost.ru/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/submit-email-template-for-moderation.md) for the provider-specific parameters and requirements.

