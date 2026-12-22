# Plumsail Documents: Convert HTML to PDF

Converts HTML to PDF in Plumsail Documents.

```
POST https://connect.mindcloud.co/v2/universal/apps/plumsailDocuments/actions/convert-html-to-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Plumsail Documents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plumsailDocuments/actions/convert-html-to-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plumsailDocuments/actions/convert-html-to-pdf/run', {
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
| `size` | string | no | Page size for the generated PDF. |
| `orientation` | string | no | Page orientation for the generated PDF. |
| `margins` | string | no | Margins definition for the generated PDF. |
| `header` | file | no | Header HTML file to upload. |
| `footer` | file | no | Footer HTML file to upload. |
| `headerUrl` | string | no | Anonymous URL to a header HTML file. |
| `footerUrl` | string | no | Anonymous URL to a footer HTML file. |
| `file` | file | no | HTML file to convert into PDF. |
| `fileUrl` | string | no | Anonymous URL to an HTML file. |
| `callbackUrl` | string | no | Webhook URL to receive async completion notifications. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "link": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `link` | string |  |

## Native endpoint

Through the native Plumsail Documents API, this operation is `POST /api/v2/convert/html-to-pdf` (base URL `https://us-api.plumsail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-html-to-pdf.md) for the provider-specific parameters and requirements.

