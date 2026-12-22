# SigningHub: Get Document Details

Retrieves document details from SigningHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/get-document-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigningHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/get-document-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": 1,
    "packageId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/get-document-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": 1,
      "packageId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | number | yes | The document ID for which the details are requested. |
| `packageId` | number | yes | The package ID of the package to which the document belongs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "certify": {},
      "document_id": 1,
      "document_name": "Ava Chen",
      "document_order": 1,
      "document_pages": 1,
      "document_type": "string",
      "form_fields": true,
      "modified_on": "2026-05-07T12:00:00.000Z",
      "template": {},
      "uploaded_on": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `certify` | object |  |
| `document_id` | number |  |
| `document_name` | string |  |
| `document_order` | number |  |
| `document_pages` | number |  |
| `document_type` | string |  |
| `form_fields` | boolean |  |
| `modified_on` | date |  |
| `template` | object |  |
| `uploaded_on` | date |  |

## Native endpoint

Through the native SigningHub API, this operation is `GET /v4/packages/:packageId/documents/:documentId/details` (base URL `https://api.signinghub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-details.md) for the provider-specific parameters and requirements.

