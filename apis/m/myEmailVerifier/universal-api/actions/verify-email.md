# MyEmailVerifier: Verify Email

Retrieves an email verification result from MyEmailVerifier by address.

```
POST https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/verify-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyEmailVerifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/verify-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "name@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/verify-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "name@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The email address to verify. Example: `name@example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Address": "string",
      "catch_all": 1,
      "Diagnosis": "string",
      "Disposable_Domain": 1,
      "Free_Domain": 1,
      "Greylisted": 1,
      "Role_Based": 1,
      "Status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Address` | string | Email address that was verified. |
| `catch_all` | number | Whether the domain accepts all recipients as 0 or 1. |
| `Diagnosis` | string | Provider diagnosis for the verification result. |
| `Disposable_Domain` | number | Whether the address uses a disposable domain as 0 or 1. |
| `Free_Domain` | number | Whether the address uses a free email provider as 0 or 1. |
| `Greylisted` | number | Whether the destination is greylisted as 0 or 1. |
| `Role_Based` | number | Whether the address is a role-based inbox as 0 or 1. |
| `Status` | string | Verification result status. |

## Native endpoint

Through the native MyEmailVerifier API, this operation is `GET /verifier/validate_single/:email/{{credentials.apiKey}}` (base URL `https://client.myemailverifier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email.md) for the provider-specific parameters and requirements.

