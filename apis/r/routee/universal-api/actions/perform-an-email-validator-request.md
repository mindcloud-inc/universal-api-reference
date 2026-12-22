# Routee: Perform an Email Validator request

Creates an email validator request in Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/perform-an-email-validator-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/perform-an-email-validator-request/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/perform-an-email-validator-request/run', {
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
| `email` | string | yes | This is the email address to perform the validation. |
| `label` | string | no | This is the label that will be given to tag a specific Email Validation request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "details": {
        "exists": true,
        "hasValidDNS": true,
        "hasValidFormat": true
      },
      "email": "ava@example.com",
      "label": "string",
      "price": 1,
      "trackingId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `details` | object |  |
| `details.exists` | boolean |  |
| `details.hasValidDNS` | boolean |  |
| `details.hasValidFormat` | boolean |  |
| `email` | string |  |
| `label` | string |  |
| `price` | number |  |
| `trackingId` | string |  |

## Native endpoint

Through the native Routee API, this operation is `POST /emailvalidator` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/perform-an-email-validator-request.md) for the provider-specific parameters and requirements.

