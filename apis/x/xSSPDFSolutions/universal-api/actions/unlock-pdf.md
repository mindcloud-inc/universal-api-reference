# XSS PDF Solutions: Unlock PDF

Creates an unlocked PDF in XSS PDF Solutions.

```
POST https://connect.mindcloud.co/v2/universal/apps/xSSPDFSolutions/actions/unlock-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XSS PDF Solutions `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xSSPDFSolutions/actions/unlock-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "Upload a password-protected PDF, or use the default sample PDF URL.",
    "password": "Password for the PDF."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xSSPDFSolutions/actions/unlock-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "Upload a password-protected PDF, or use the default sample PDF URL.",
      "password": "Password for the PDF."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | file | yes | The locked PDF file to be unlocked. Default: `https://raw.githubusercontent.com/ArturT/Test-PDF-Files/master/encrypted.pdf`. Example: `Upload a password-protected PDF, or use the default sample PDF URL.`. |
| `password` | string | yes | The password to unlock the protected PDF. Default: `kanbanery`. Example: `Password for the PDF.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Ava Chen",
      "output": {
        "data": {
          "result": "string"
        },
        "files": {
          "content": "string",
          "name": "Ava Chen",
          "path": "string"
        },
        "result": "string"
      },
      "status": "string",
      "steps": {
        "name": "Ava Chen",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Unique ID of the request. |
| `name` | string | The name of the operation. |
| `output.data.result` | string | Detailed operation result. |
| `output.files` | array<object> | Files returned by the operation. |
| `output.files.content` | string | Output file content when returned inline. |
| `output.files.name` | string | Name of the output file. |
| `output.files.path` | string | URL to access the output file. |
| `output.result` | string | Result message from the operation. |
| `status` | string | The current status of the process. |
| `steps` | array<object> | List of processing steps. |
| `steps.name` | string | Name of the processing step. |
| `steps.status` | string | Status of the processing step. |

## Native endpoint

Through the native XSS PDF Solutions API, this operation is `POST /api/33` (base URL `https://api.xss-cross-service-solutions.com/solutions/solutions`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unlock-pdf.md) for the provider-specific parameters and requirements.

