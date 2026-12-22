# API Labz: Email Validator

Validates an email address with API Labz.

```
POST https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/email-validator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a API Labz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/email-validator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/email-validator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailAddress": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailAddress` | string | yes | Email address to validate |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autocorrect": "string",
      "deliverability": "string",
      "email": "ava@example.com",
      "isCatchallEmail": {
        "text": "ava@example.com",
        "value": true
      },
      "isDisposableEmail": {
        "text": "ava@example.com",
        "value": true
      },
      "isFreeEmail": {
        "text": "ava@example.com",
        "value": true
      },
      "isMxFound": {
        "text": "string",
        "value": true
      },
      "isRoleEmail": {
        "text": "ava@example.com",
        "value": true
      },
      "isSmtpValid": {
        "text": "string",
        "value": true
      },
      "isValidFormat": {
        "text": "string",
        "value": true
      },
      "qualityScore": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autocorrect` | string |  |
| `deliverability` | string |  |
| `email` | string |  |
| `isCatchallEmail.text` | string |  |
| `isCatchallEmail.value` | boolean |  |
| `isDisposableEmail.text` | string |  |
| `isDisposableEmail.value` | boolean |  |
| `isFreeEmail.text` | string |  |
| `isFreeEmail.value` | boolean |  |
| `isMxFound.text` | string |  |
| `isMxFound.value` | boolean |  |
| `isRoleEmail.text` | string |  |
| `isRoleEmail.value` | boolean |  |
| `isSmtpValid.text` | string |  |
| `isSmtpValid.value` | boolean |  |
| `isValidFormat.text` | string |  |
| `isValidFormat.value` | boolean |  |
| `qualityScore` | string |  |

## Native endpoint

Through the native API Labz API, this operation is `POST /module/111` (base URL `https://hub.apilabz.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/email-validator.md) for the provider-specific parameters and requirements.

