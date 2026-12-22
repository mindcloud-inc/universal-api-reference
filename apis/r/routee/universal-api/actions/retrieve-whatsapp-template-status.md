# Routee: Retrieve Whatsapp template status

Retrieves WhatsApp template status from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-whatsapp-template-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-whatsapp-template-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-whatsapp-template-status/run', {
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
| `templateId` | string | yes | Referenced template |

## Response

```json
{
  "success": true,
  "data": [
    {
      "localizations": [
        [
          {}
        ]
      ],
      "templateCategory": "string",
      "templateName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `localizations[]` | array<object> |  |
| `localizations[].components[]` | array<object> |  |
| `localizations[].components[].text` | string |  |
| `localizations[].components[].type` | string |  |
| `localizations[].language` | string |  |
| `localizations[].rejectionReason` | string |  |
| `localizations[].status` | string |  |
| `templateCategory` | string |  |
| `templateName` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /accounts/templates/:templateId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-whatsapp-template-status.md) for the provider-specific parameters and requirements.

