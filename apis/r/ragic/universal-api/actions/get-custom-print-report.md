# Ragic: Get Custom Print Report

Retrieves a custom print report from Ragic.

```
POST https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-custom-print-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ragic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-custom-print-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tabFolderPath": "ragic-setup",
    "sheetIndex": "8",
    "recordId": "0",
    "fileFormat": "pdf",
    "ragicCustomPrintTemplateId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-custom-print-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tabFolderPath": "ragic-setup",
      "sheetIndex": "8",
      "recordId": "0",
      "fileFormat": "pdf",
      "ragicCustomPrintTemplateId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tabFolderPath` | string | yes | The folder path from the Ragic URL, for example `ragic-setup`. Default: `ragic-setup`. |
| `sheetIndex` | number | yes | The sheet number from the Ragic URL. Default: `8`. |
| `recordId` | number | yes | The record ID from the Ragic record URL. Default: `0`. |
| `fileFormat` | string | yes | The export file format. Supported values are `pdf`, `png`, and `docx`. Default: `pdf`. |
| `ragicCustomPrintTemplateId` | number | yes | The Custom Print Report template ID copied from a Ragic download URL. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileNameRefDomainId` | number | no | Optional field ID whose value will be used as the downloaded file name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `type` | string |  |

## Native endpoint

Through the native Ragic API, this operation is `GET /:tabFolderPath/:sheetIndex/:recordId.carbone` (base URL `{{credentials.serverUrl}}/mindcloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-custom-print-report.md) for the provider-specific parameters and requirements.

