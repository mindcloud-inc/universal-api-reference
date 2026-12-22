# Yousign: Download Signature Request Documents

Downloads documents from a Yousign signature request.

```
POST https://connect.mindcloud.co/v2/universal/apps/yousign/actions/download-signature-request-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yousign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yousign/actions/download-signature-request-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "signatureRequestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yousign/actions/download-signature-request-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "signatureRequestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `signatureRequestId` | string | yes | The Yousign signature request ID. |
| `version` | string | no | Which document version to download. |
| `archive` | boolean | no | Force ZIP archive download. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Yousign API returns.

## Native endpoint

Through the native Yousign API, this operation is `GET /signature_requests/:signatureRequestId/documents/download` (base URL `https://api-sandbox.yousign.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-signature-request-documents.md) for the provider-specific parameters and requirements.

