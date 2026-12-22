# SelectPdf: Merge PDF Files



```
POST https://connect.mindcloud.co/v2/universal/apps/selectPdf/actions/merge-pdf-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SelectPdf `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selectPdf/actions/merge-pdf-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file1": "string",
    "file2": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/selectPdf/actions/merge-pdf-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file1": "string",
      "file2": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file1` | file | yes | The first PDF file to merge. |
| `file2` | file | yes | The second PDF file to merge. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | Binary bytes of the merged PDF file. |
| `type` | string | Runtime payload type for the merged PDF buffer. |

## Native endpoint

Through the native SelectPdf API, this operation is `POST /pdfmerge/` (base URL `https://selectpdf.com/api2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/merge-pdf-files.md) for the provider-specific parameters and requirements.

