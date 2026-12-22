# Plumsail Documents: Fill DOCX Merge Fields

Fills merge fields in a DOCX document in Plumsail Documents.

```
POST https://connect.mindcloud.co/v2/universal/apps/plumsailDocuments/actions/fill-docx-merge-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Plumsail Documents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plumsailDocuments/actions/fill-docx-merge-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plumsailDocuments/actions/fill-docx-merge-fields/run', {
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
| `data` | string | no | JSON object with values to merge into the DOCX file. |
| `file` | file | no | DOCX document to upload. |
| `fileUrl` | string | no | Anonymous URL to a DOCX document. |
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

Through the native Plumsail Documents API, this operation is `POST /api/v2/generate/from-fillable-docx` (base URL `https://us-api.plumsail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fill-docx-merge-fields.md) for the provider-specific parameters and requirements.

