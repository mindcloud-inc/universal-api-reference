# Enrich.so: Validate a Single Email

Validates an email address in Enrich.so.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/validate-single-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/validate-single-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "sarah.chen@stripe.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/validate-single-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "sarah.chen@stripe.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to validate. Default: `sarah.chen@stripe.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confidence": "string",
      "email": "ava@example.com",
      "hasSEG": true,
      "isCatchAll": true,
      "isFederated": true,
      "message": "string",
      "provider": "string",
      "result": "string",
      "segProvider": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confidence` | string | Confidence level for the validation result. |
| `email` | string | Email address that was validated. |
| `hasSEG` | boolean | Whether a secure email gateway was detected. |
| `isCatchAll` | boolean | Whether the domain is catch-all. |
| `isFederated` | boolean | Whether the mailbox uses federated identity. |
| `message` | string | Provider explanation for the validation result. |
| `provider` | string | Detected mail provider. |
| `result` | string | Validation result such as valid, invalid, or risky. |
| `segProvider` | string | Detected secure email gateway provider. |

## Native endpoint

Through the native Enrich.so API, this operation is `POST /email-validation` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-single-email.md) for the provider-specific parameters and requirements.

