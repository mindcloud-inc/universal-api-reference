# Brevo: Get Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brevo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Contact identifier (email or contact ID). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "sms": "string"
      },
      "createdAt": "string",
      "email": "ava@example.com",
      "emailBlacklisted": true,
      "id": 1,
      "listIds": [
        1
      ],
      "modifiedAt": "string",
      "smsBlacklisted": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.sms` | string |  |
| `createdAt` | string |  |
| `email` | string |  |
| `emailBlacklisted` | boolean |  |
| `id` | number |  |
| `listIds[]` | number |  |
| `modifiedAt` | string |  |
| `smsBlacklisted` | boolean |  |

## Native endpoint

Through the native Brevo API, this operation is `GET /v3/contacts/:identifier` (base URL `https://api.brevo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

