# Xodo Sign: Reassign Signer

Reassigns a document signer to another person in Xodo Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/reassign-signer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xodo Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/reassign-signer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "business_id": "string",
    "document_hash": "string",
    "signer_id": "string",
    "new_signer_name": "Ava Chen",
    "new_signer_email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/reassign-signer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "business_id": "string",
      "document_hash": "string",
      "signer_id": "string",
      "new_signer_name": "Ava Chen",
      "new_signer_email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `business_id` | string | yes | Business ID to scope the reassignment request. |
| `document_hash` | string | yes | Unique document hash whose signer should be reassigned. |
| `signer_id` | string | yes | Signer ID that should be replaced. |
| `new_signer_name` | string | yes | Display name of the replacement signer. |
| `new_signer_email` | string | yes | Email address of the replacement signer. |
| `reason` | string | no | Optional reason for the reassignment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the signer reassignment request succeeded. |

## Native endpoint

Through the native Xodo Sign API, this operation is `POST /reassign` (base URL `https://api.eversign.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reassign-signer.md) for the provider-specific parameters and requirements.

