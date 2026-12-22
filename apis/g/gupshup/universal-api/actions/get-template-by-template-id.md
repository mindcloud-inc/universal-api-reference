# Gupshup: Get Template By Template ID

Retrieves a template by template ID from Gupshup.

```
POST https://connect.mindcloud.co/v2/universal/apps/gupshup/actions/get-template-by-template-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gupshup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gupshup/actions/get-template-by-template-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "templateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gupshup/actions/get-template-by-template-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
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
| `appId` | string | yes | Gupshup app ID. |
| `templateId` | string | yes | Gupshup template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "elementName": "Ava Chen",
      "id": "string",
      "languageCode": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Template category. |
| `elementName` | string | Template element name. |
| `id` | string | Gupshup template ID. |
| `languageCode` | string | Template language code. |
| `status` | string | Template approval/status value. |

## Native endpoint

Through the native Gupshup API, this operation is `GET /wa/app/{app_id}/template/{template_id}` (base URL `https://api.gupshup.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-by-template-id.md) for the provider-specific parameters and requirements.

