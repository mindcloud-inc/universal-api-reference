# IgniSign: Get Signature Request Context



```
POST https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/get-signature-request-context/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IgniSign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/get-signature-request-context/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/get-signature-request-context/run', {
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
| `signatureRequestId` | string | yes | The IgniSign signature request ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "documentIds": [
        "string"
      ],
      "documents": [
        {}
      ],
      "signerIds": [
        "string"
      ],
      "signers": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `documentIds` | array<string> |  |
| `documents` | array<object> |  |
| `signerIds` | array<string> |  |
| `signers` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native IgniSign API, this operation is `GET /v4/signature-requests/:signatureRequestId/context` (base URL `https://api.ignisign.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signature-request-context.md) for the provider-specific parameters and requirements.

