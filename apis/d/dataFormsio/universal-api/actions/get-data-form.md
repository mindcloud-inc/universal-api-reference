# DataForms.io: Get Data Form

Retrieves a data form from DataForms.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/get-data-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForms.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/get-data-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/get-data-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The DataForms.io form identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "allowMultipleSubmissions": true,
        "createdAt": "string",
        "headline": "string",
        "id": "string",
        "lockAfterSubmission": true,
        "redirectUrl": "https://example.com",
        "templateId": "string",
        "type": "string",
        "updatedAt": "string",
        "url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.allowMultipleSubmissions` | boolean |  |
| `data.createdAt` | string |  |
| `data.headline` | string |  |
| `data.id` | string |  |
| `data.lockAfterSubmission` | boolean |  |
| `data.redirectUrl` | string |  |
| `data.templateId` | string |  |
| `data.type` | string |  |
| `data.updatedAt` | string |  |
| `data.url` | string |  |

## Native endpoint

Through the native DataForms.io API, this operation is `GET /dataforms/{form_id}` (base URL `https://api.dataforms.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-form.md) for the provider-specific parameters and requirements.

