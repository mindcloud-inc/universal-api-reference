# Crossmint: Get Credential by Credential ID

Retrieves a credential from Crossmint by credential ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/get-credential-by-credential-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crossmint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/get-credential-by-credential-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "urn:uuid:ff8be7d6-adc3-4524-b8ee-737564d31357"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/get-credential-by-credential-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "urn:uuid:ff8be7d6-adc3-4524-b8ee-737564d31357"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Credential identifier in `urn:uuid:<UUID>` format. Example: `urn:uuid:ff8be7d6-adc3-4524-b8ee-737564d31357`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "encryptedCredential": {},
      "unencryptedCredential": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `encryptedCredential` | object | Encrypted credential payload returned by Crossmint. |
| `unencryptedCredential` | object | Readable credential payload returned by Crossmint. |

## Native endpoint

Through the native Crossmint API, this operation is `GET /v1-alpha1/credentials/:id` (base URL `https://staging.crossmint.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credential-by-credential-id.md) for the provider-specific parameters and requirements.

