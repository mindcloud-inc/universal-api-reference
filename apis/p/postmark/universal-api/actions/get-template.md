# Postmark: Get Template

Retrieves a template from Postmark.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateIdOrAlias": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateIdOrAlias": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateIdOrAlias` | string | yes | The Postmark template ID or alias. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Active": true,
      "Alias": "string",
      "AssociatedServerId": 1,
      "HtmlBody": "string",
      "LayoutTemplate": "string",
      "Name": "Ava Chen",
      "Subject": "string",
      "TemplateId": 1,
      "TemplateType": "string",
      "TextBody": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Active` | boolean |  |
| `Alias` | string |  |
| `AssociatedServerId` | number |  |
| `HtmlBody` | string |  |
| `LayoutTemplate` | string |  |
| `Name` | string |  |
| `Subject` | string |  |
| `TemplateId` | number |  |
| `TemplateType` | string |  |
| `TextBody` | string |  |

## Native endpoint

Through the native Postmark API, this operation is `GET /templates/:templateIdOrAlias` (base URL `https://api.postmarkapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

