# Zoho Sign: Get Template Details

Retrieves template details from Zoho Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoSign/actions/get-template-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSign/actions/get-template-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoSign/actions/get-template-details/run', {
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
| `templateId` | string | yes | Zoho Sign template identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "message": "string",
      "status": "string",
      "templates": {
        "actions": [
          {}
        ],
        "createdTime": 1,
        "description": "string",
        "documentIds": [
          {}
        ],
        "emailReminders": true,
        "expirationDays": 1,
        "isSequential": true,
        "modifiedTime": 1,
        "notes": "string",
        "ownerEmail": "ava@example.com",
        "requestTypeId": "string",
        "requestTypeName": "Ava Chen",
        "templateId": "string",
        "templateName": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `message` | string |  |
| `status` | string |  |
| `templates` | object |  |
| `templates.actions` | array<object> |  |
| `templates.createdTime` | number |  |
| `templates.description` | string |  |
| `templates.documentIds` | array<object> |  |
| `templates.emailReminders` | boolean |  |
| `templates.expirationDays` | number |  |
| `templates.isSequential` | boolean |  |
| `templates.modifiedTime` | number |  |
| `templates.notes` | string |  |
| `templates.ownerEmail` | string |  |
| `templates.requestTypeId` | string |  |
| `templates.requestTypeName` | string |  |
| `templates.templateId` | string |  |
| `templates.templateName` | string |  |

## Native endpoint

Through the native Zoho Sign API, this operation is `GET /templates/:templateId` (base URL `https://sign.zoho.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-details.md) for the provider-specific parameters and requirements.

