# Cloudmersive Data Validation: Fully Validate Email Address

Fully validates an email address with Cloudmersive Data Validation.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/fully-validate-email-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Data Validation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/fully-validate-email-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/fully-validate-email-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to fully validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Domain": "string",
      "IsCatchallDomain": true,
      "IsDisposable": true,
      "IsFreeEmailProvider": true,
      "MailServerUsedForValidation": "string",
      "Valid_Domain": true,
      "Valid_SMTP": true,
      "Valid_Syntax": true,
      "ValidAddress": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Domain` | string |  |
| `IsCatchallDomain` | boolean |  |
| `IsDisposable` | boolean |  |
| `IsFreeEmailProvider` | boolean |  |
| `MailServerUsedForValidation` | string |  |
| `Valid_Domain` | boolean |  |
| `Valid_SMTP` | boolean |  |
| `Valid_Syntax` | boolean |  |
| `ValidAddress` | boolean |  |

## Native endpoint

Through the native Cloudmersive Data Validation API, this operation is `POST /validate/email/address/full` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fully-validate-email-address.md) for the provider-specific parameters and requirements.

