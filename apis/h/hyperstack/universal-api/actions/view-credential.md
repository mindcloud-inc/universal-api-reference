# Hyperstack Certificates: View Credential



```
POST https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/view-credential/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperstack Certificates `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/view-credential/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "document_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/view-credential/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "document_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `document_id` | string | yes | The credential document identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documentId": "string",
      "documentUrl": "https://example.com",
      "group": {},
      "issuedOn": "string",
      "metadata": {},
      "privacy": "string",
      "recipient": {},
      "status": "string",
      "success": true,
      "validUntil": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documentId` | string | Credential document identifier. |
| `documentUrl` | string | Public URL for the credential. |
| `group` | object | Credential group summary. |
| `issuedOn` | string | ISO timestamp when the credential was issued. |
| `metadata` | object | Additional credential metadata. |
| `privacy` | string | Credential visibility mode. |
| `recipient` | object | Recipient identity for the credential. |
| `status` | string | Credential lifecycle status. |
| `success` | boolean | Whether the credential was loaded successfully. |
| `validUntil` | string | ISO timestamp when the credential expires, if any. |

## Native endpoint

Through the native Hyperstack Certificates API, this operation is `GET /credential/:document_id/view` (base URL `https://api.thehyperstack.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-credential.md) for the provider-specific parameters and requirements.

