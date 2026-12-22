# Kommunicate: Send Custom Input Field Message

Creates a custom input field message in Kommunicate.

```
POST https://connect.mindcloud.co/v2/universal/apps/kommunicate/actions/send-custom-input-field-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kommunicate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kommunicate/actions/send-custom-input-field-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string",
    "message": "string",
    "fromUserName": "Ava Chen",
    "label": "string",
    "field": "string",
    "fieldType": "string",
    "placeholder": "string",
    "updateUserDetails": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kommunicate/actions/send-custom-input-field-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string",
      "message": "string",
      "fromUserName": "Ava Chen",
      "label": "string",
      "field": "string",
      "fieldType": "string",
      "placeholder": "string",
      "updateUserDetails": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes |  |
| `message` | string | yes |  |
| `fromUserName` | string | yes |  |
| `label` | string | yes |  |
| `field` | string | yes |  |
| `fieldType` | string | yes |  |
| `placeholder` | string | yes |  |
| `updateUserDetails` | boolean | yes |  |
| `validationRegex` | string | no |  |
| `validationErrorText` | string | no |  |
| `triggerEvent` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "messageKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `messageKey` | string |  |

## Native endpoint

Through the native Kommunicate API, this operation is `POST /rest/ws/message/v2/send` (base URL `https://services.kommunicate.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-custom-input-field-message.md) for the provider-specific parameters and requirements.

