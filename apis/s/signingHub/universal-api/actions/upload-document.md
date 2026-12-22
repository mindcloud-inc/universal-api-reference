# SigningHub: Upload Document

Uploads a document to SigningHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/upload-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigningHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/upload-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "packageId": "11191528",
    "file": "Raw binary document content"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/upload-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "packageId": "11191528",
      "file": "Raw binary document content"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `packageId` | number | yes | Package ID of the package to which the document is being added. Example: `11191528`. |
| `file` | string | yes | Raw binary document content to upload. Example: `Raw binary document content`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "document_id": 1,
      "document_name": "Ava Chen",
      "document_pages": 1,
      "document_type": "string",
      "package_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `document_id` | number |  |
| `document_name` | string |  |
| `document_pages` | number |  |
| `document_type` | string |  |
| `package_name` | string |  |

## Native endpoint

Through the native SigningHub API, this operation is `POST /v4/packages/:packageId/documents` (base URL `https://api.signinghub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-document.md) for the provider-specific parameters and requirements.

