# Feathery: List Document Envelopes



```
POST https://connect.mindcloud.co/v2/universal/apps/feathery/actions/list-document-envelopes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Feathery `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feathery/actions/list-document-envelopes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "type": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feathery/actions/list-document-envelopes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "type": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | If type is `document`, this is the document ID. If type is `user`, this is the user ID. |
| `type` | string | yes | Either `document` or `user`, specifying how to look up envelopes of interest. One of: `0`, `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "document": "string",
      "file": "string",
      "id": "string",
      "sender": "string",
      "signed": true,
      "signer": "string",
      "tags": [
        "string"
      ],
      "type": "string",
      "user": "string",
      "viewed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | When the envelope was created. |
| `document` | string | The document template ID when present. |
| `file` | string | The file URL for the envelope. |
| `id` | string | The envelope ID. |
| `sender` | string | The sender email when present. |
| `signed` | boolean | Whether the signer signed the envelope. |
| `signer` | string | The signer email when present. |
| `tags` | array<string> | Envelope tags. |
| `type` | string | The document type. |
| `user` | string | The Feathery user ID when present. |
| `viewed` | boolean | Whether the signer viewed the envelope. |

## Native endpoint

Through the native Feathery API, this operation is `GET /api/document/envelope/` (base URL `https://api.feathery.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-document-envelopes.md) for the provider-specific parameters and requirements.

