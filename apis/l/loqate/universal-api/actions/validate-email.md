# Loqate: Validate Email

Validates an email address with Loqate.

```
POST https://connect.mindcloud.co/v2/universal/apps/loqate/actions/validate-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loqate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/validate-email/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loqate/actions/validate-email/run', {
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
| `email` | string | yes | The email address to verify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "duration": 1,
      "emailAddress": "ava@example.com",
      "isComplainerOrFraudRisk": true,
      "isDisposableOrTemporary": true,
      "responseCode": "string",
      "responseMessage": "string",
      "userAccount": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `duration` | number |  |
| `emailAddress` | string |  |
| `isComplainerOrFraudRisk` | boolean |  |
| `isDisposableOrTemporary` | boolean |  |
| `responseCode` | string |  |
| `responseMessage` | string |  |
| `userAccount` | string |  |

## Native endpoint

Through the native Loqate API, this operation is `GET /EmailValidation/Interactive/Validate/v2.00/json6.ws` (base URL `https://api.addressy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-email.md) for the provider-specific parameters and requirements.

