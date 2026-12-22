# Lumin: Get Signing Link



```
POST https://connect.mindcloud.co/v2/universal/apps/lumin/actions/get-signing-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lumin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lumin/actions/get-signing-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "signatureRequestId": "string",
    "signerEmail": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lumin/actions/get-signing-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "signatureRequestId": "string",
      "signerEmail": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `signatureRequestId` | string | yes | ID of the signature request. |
| `signerEmail` | string | yes | Email address of the signer whose signing link should be generated. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "signerEmail": "ava@example.com",
      "status": "string",
      "viewUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `signerEmail` | string |  |
| `status` | string |  |
| `viewUrl` | string |  |

## Native endpoint

Through the native Lumin API, this operation is `POST /signature_request/:signature_request_id/signing-link` (base URL `https://api.luminpdf.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signing-link.md) for the provider-specific parameters and requirements.

