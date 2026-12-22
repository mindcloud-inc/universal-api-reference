# Docmosis: Get Template Details



```
POST https://connect.mindcloud.co/v2/universal/apps/docmosis/actions/get-template-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docmosis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docmosis/actions/get-template-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateName": "/mindcloud/stage3/docmosis-stage3-template.docx"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docmosis/actions/get-template-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateName": "/mindcloud/stage3/docmosis-stage3-template.docx"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateName` | string | yes | The name of the template to inspect. Example: `/mindcloud/stage3/docmosis-stage3-template.docx`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stringify` | boolean | no | Whether to stringify the JSON result. Example: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "longMsg": "string",
      "shortMsg": "string",
      "succeeded": true,
      "templateDetails": {
        "isSystemTemplate": "string",
        "lastModifiedISO8601": "string",
        "lastModifiedMillisSinceEpoch": "string",
        "md5": "string",
        "name": "Ava Chen",
        "sizeBytes": "string",
        "templateDescription": "string",
        "templateDevMode": "string",
        "templateHasErrors": "string",
        "templatePlainTextFieldPrefix": "string",
        "templatePlainTextFieldSuffix": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `longMsg` | string |  |
| `shortMsg` | string |  |
| `succeeded` | boolean |  |
| `templateDetails.isSystemTemplate` | string |  |
| `templateDetails.lastModifiedISO8601` | string |  |
| `templateDetails.lastModifiedMillisSinceEpoch` | string |  |
| `templateDetails.md5` | string |  |
| `templateDetails.name` | string |  |
| `templateDetails.sizeBytes` | string |  |
| `templateDetails.templateDescription` | string |  |
| `templateDetails.templateDevMode` | string |  |
| `templateDetails.templateHasErrors` | string |  |
| `templateDetails.templatePlainTextFieldPrefix` | string |  |
| `templateDetails.templatePlainTextFieldSuffix` | string |  |

## Native endpoint

Through the native Docmosis API, this operation is `POST /getTemplateDetails` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-details.md) for the provider-specific parameters and requirements.

