# PdfFiller: List Template Fields

Retrieves fields for a PdfFiller template.

```
POST https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/list-template-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PdfFiller `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/list-template-fields/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/list-template-fields/run', {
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
| `templateId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowCustomText": true,
      "fillable": true,
      "format": "string",
      "initial": "string",
      "label": "string",
      "list": [
        "string"
      ],
      "maxChars": 1,
      "maxLines": 1,
      "name": "Ava Chen",
      "radioGroup": "string",
      "required": true,
      "type": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowCustomText` | boolean |  |
| `fillable` | boolean |  |
| `format` | string |  |
| `initial` | string |  |
| `label` | string |  |
| `list` | array<string> |  |
| `maxChars` | number |  |
| `maxLines` | number |  |
| `name` | string |  |
| `radioGroup` | string |  |
| `required` | boolean |  |
| `type` | string |  |
| `value` | string |  |

## Native endpoint

Through the native PdfFiller API, this operation is `GET /v2/templates/:templateId/fields` (base URL `https://api.pdffiller.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-template-fields.md) for the provider-specific parameters and requirements.

