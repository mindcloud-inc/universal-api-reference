# Routee: Track an Email Validator request

Tracks an email validator request in Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-an-email-validator-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-an-email-validator-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-an-email-validator-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trackingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trackingId` | string | yes | The unique tracking id of the Email Validation request to track |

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

Through the native Routee API, this operation is `GET /emailvalidator/tracking/:trackingId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-an-email-validator-request.md) for the provider-specific parameters and requirements.

