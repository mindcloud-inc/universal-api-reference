# Brevo: Get SMTP Template



```
POST https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-smtp-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brevo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-smtp-template/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-smtp-template/run', {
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
| `templateId` | string | yes | SMTP template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "doiTemplate": true,
      "htmlContent": "string",
      "id": 1,
      "isActive": true,
      "modifiedAt": "string",
      "name": "Ava Chen",
      "replyTo": "string",
      "sender": {
        "email": "ava@example.com",
        "id": 1,
        "name": "Ava Chen"
      },
      "subject": "string",
      "tag": "string",
      "testSent": true,
      "toField": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `doiTemplate` | boolean |  |
| `htmlContent` | string |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `modifiedAt` | string |  |
| `name` | string |  |
| `replyTo` | string |  |
| `sender.email` | string |  |
| `sender.id` | number |  |
| `sender.name` | string |  |
| `subject` | string |  |
| `tag` | string |  |
| `testSent` | boolean |  |
| `toField` | string |  |

## Native endpoint

Through the native Brevo API, this operation is `GET /v3/smtp/templates/:templateId` (base URL `https://api.brevo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-smtp-template.md) for the provider-specific parameters and requirements.

