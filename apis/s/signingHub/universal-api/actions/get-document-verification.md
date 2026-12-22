# SigningHub: Get Document Verification

Retrieves document verification details from SigningHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/get-document-verification/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigningHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/get-document-verification/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/get-document-verification/run', {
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
| `documentId` | number | yes | The document ID to verify. |
| `packageId` | number | yes | Package ID of the package to which the document belongs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "certified": true,
      "error_message": "string",
      "field_name": "Ava Chen",
      "ltv": true,
      "page_number": 1,
      "qualified": true,
      "signature_status": "string",
      "signer_name": "Ava Chen",
      "signing_time": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `certified` | boolean |  |
| `error_message` | string |  |
| `field_name` | string |  |
| `ltv` | boolean |  |
| `page_number` | number |  |
| `qualified` | boolean |  |
| `signature_status` | string |  |
| `signer_name` | string |  |
| `signing_time` | date |  |

## Native endpoint

Through the native SigningHub API, this operation is `GET /v4/packages/:packageId/documents/:documentId/verification` (base URL `https://api.signinghub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-verification.md) for the provider-specific parameters and requirements.

