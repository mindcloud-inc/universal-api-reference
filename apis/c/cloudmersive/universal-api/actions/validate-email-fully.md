# Cloudmersive: Validate Email Fully

Fully validates an email address in Cloudmersive.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/validate-email-fully/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/validate-email-fully/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/validate-email-fully/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | no | Email address to validate fully. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "isCatchallDomain": true,
      "isDisposable": true,
      "isFreeEmailProvider": true,
      "mailServerUsedForValidation": "string",
      "validAddress": true,
      "validDomain": true,
      "validSmtp": true,
      "validSyntax": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `isCatchallDomain` | boolean |  |
| `isDisposable` | boolean |  |
| `isFreeEmailProvider` | boolean |  |
| `mailServerUsedForValidation` | string |  |
| `validAddress` | boolean |  |
| `validDomain` | boolean |  |
| `validSmtp` | boolean |  |
| `validSyntax` | boolean |  |

## Native endpoint

Through the native Cloudmersive API, this operation is `POST /validate/email/address/full` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-email-fully.md) for the provider-specific parameters and requirements.

