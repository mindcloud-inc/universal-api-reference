# DigiSigner Universal API Examples

These examples use the MindCloud API key and DigiSigner connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Document Fields

Retrieves document fields from DigiSigner by document ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiSigner/actions/get-document-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digiSigner/actions/get-document-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "document_fields": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Document Fields action reference](actions/get-document-fields.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/digiSigner/latest/actions/get-document-fields).

## Send Signature Request

Creates a signature request in DigiSigner.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiSigner/actions/send-signature-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documents[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digiSigner/actions/send-signature-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documents[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "documents": [
        {}
      ],
      "embedded": true,
      "hide_text_tags": true,
      "is_completed": true,
      "send_documents_as_bundle": true,
      "send_emails": true,
      "send_reminder_emails": true,
      "signature_request_id": "string",
      "use_text_tags": true
    }
  ],
  "meta": {}
}
```

See the full [Send Signature Request action reference](actions/send-signature-request.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/digiSigner/latest/actions/send-signature-request).
