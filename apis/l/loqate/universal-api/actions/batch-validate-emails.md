# Loqate: Batch Validate Emails

Validates multiple email addresses with Loqate.

```
POST https://connect.mindcloud.co/v2/universal/apps/loqate/actions/batch-validate-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loqate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/batch-validate-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emails": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loqate/actions/batch-validate-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emails": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emails` | string | yes | Comma-separated email addresses to verify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": "string",
      "domain": "string",
      "emailAddress": "ava@example.com",
      "isDisposible": true,
      "isSystemMailbox": true,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | string |  |
| `domain` | string |  |
| `emailAddress` | string |  |
| `isDisposible` | boolean |  |
| `isSystemMailbox` | boolean |  |
| `status` | string |  |

## Native endpoint

Through the native Loqate API, this operation is `GET /EmailValidation/Batch/Validate/v1.20/json6.ws` (base URL `https://api.addressy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-validate-emails.md) for the provider-specific parameters and requirements.

