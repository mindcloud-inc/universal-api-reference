# Dotdigital: Get Subscriptions for Contact

Retrieves subscriptions for a contact from Dotdigital.

```
POST https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-subscriptions-for-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dotdigital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-subscriptions-for-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "john@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-subscriptions-for-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "john@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Example: `john@example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {
        "email": "ava@example.com",
        "emailType": "ava@example.com",
        "id": 1,
        "optInType": "string",
        "status": "string"
      },
      "marketingPreferenceOptIns": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact` | object |  |
| `contact.email` | string |  |
| `contact.emailType` | string |  |
| `contact.id` | number |  |
| `contact.optInType` | string |  |
| `contact.status` | string |  |
| `marketingPreferenceOptIns` | array<object> |  |

## Native endpoint

Through the native Dotdigital API, this operation is `GET /v2/contacts/:email/subscriptions` (base URL `https://r2-api.dotmailer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscriptions-for-contact.md) for the provider-specific parameters and requirements.

