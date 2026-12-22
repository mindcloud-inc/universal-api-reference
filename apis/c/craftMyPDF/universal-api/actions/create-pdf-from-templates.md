# CraftMyPDF: Create PDF from templates

Creates a PDF from templates in CraftMyPDF.

```
POST https://connect.mindcloud.co/v2/universal/apps/craftMyPDF/actions/create-pdf-from-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CraftMyPDF `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/craftMyPDF/actions/create-pdf-from-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templates[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/craftMyPDF/actions/create-pdf-from-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templates[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templates[]` | array<object> | yes |  |
| `data` | object | no |  |
| `exportType` | string | no |  |
| `expiration` | number | no |  |
| `outputFile` | string | no |  |
| `paging` | string | no |  |
| `cloudStorage` | number | no |  |
| `postactionS3Filekey` | string | no |  |
| `postactionS3Bucket` | string | no |  |
| `imageResampleRes` | number | no |  |
| `resizeImages` | boolean | no |  |
| `resizeMaxWidth` | number | no |  |
| `resizeMaxHeight` | number | no |  |
| `resizeFormat` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "file": "string",
      "fileSize": 1,
      "status": "string",
      "totalPages": 1,
      "transactionRef": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `file` | string |  |
| `fileSize` | number |  |
| `status` | string |  |
| `totalPages` | number |  |
| `transactionRef` | string |  |

## Native endpoint

Through the native CraftMyPDF API, this operation is `POST /create-merge` (base URL `https://api.craftmypdf.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-pdf-from-templates.md) for the provider-specific parameters and requirements.

