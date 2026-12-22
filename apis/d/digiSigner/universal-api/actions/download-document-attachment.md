# DigiSigner: Download Document Attachment

Downloads a document attachment from DigiSigner by field ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/digiSigner/actions/download-document-attachment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DigiSigner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiSigner/actions/download-document-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "5be88823-3ff5-4ec4-8175-459dee50f7fb",
    "fieldApiId": "06e28f74-1464-4890-9825-4ec0df1357c5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digiSigner/actions/download-document-attachment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "5be88823-3ff5-4ec4-8175-459dee50f7fb",
      "fieldApiId": "06e28f74-1464-4890-9825-4ec0df1357c5"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | string | yes | DigiSigner document_id that contains the filled attachment field. Use a document from Upload Document, a callback payload, or a signature request response. Example: `5be88823-3ff5-4ec4-8175-459dee50f7fb`. |
| `fieldApiId` | string | yes | The api_id of a filled document field where Get Document Fields returns type ATTACHMENT and status FILLED. Example: `06e28f74-1464-4890-9825-4ec0df1357c5`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native DigiSigner API returns.

## Native endpoint

Through the native DigiSigner API, this operation is `GET /documents/:documentId/fields/:fieldApiId/attachment` (base URL `https://api.digisigner.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-document-attachment.md) for the provider-specific parameters and requirements.

