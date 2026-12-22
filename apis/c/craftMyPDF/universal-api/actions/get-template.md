# CraftMyPDF: Get template

Retrieves a template record from CraftMyPDF.

```
POST https://connect.mindcloud.co/v2/universal/apps/craftMyPDF/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CraftMyPDF `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/craftMyPDF/actions/get-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/craftMyPDF/actions/get-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | no |  |
| `version` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "json": "string",
      "name": "Ava Chen",
      "status": "string",
      "templateId": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body` | string |  |
| `json` | string |  |
| `name` | string |  |
| `status` | string |  |
| `templateId` | string |  |
| `version` | string |  |

## Native endpoint

Through the native CraftMyPDF API, this operation is `GET /get-template` (base URL `https://api.craftmypdf.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

