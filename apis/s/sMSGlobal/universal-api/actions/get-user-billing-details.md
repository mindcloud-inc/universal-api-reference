# SMSGlobal: Get User Billing Details

Retrieves billing details for the authenticated SMSGlobal account.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-user-billing-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSGlobal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-user-billing-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-user-billing-details/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "city": "string",
      "country": "string",
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen",
      "phone": "string",
      "postcode": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Street address. |
| `city` | string | City. |
| `country` | string | Country. |
| `email` | string | Primary account email address. |
| `id` | number | SMSGlobal account identifier. |
| `name` | string | Account display name. |
| `phone` | string | Primary account phone number. |
| `postcode` | string | Postal code. |
| `state` | string | State or region. |

## Native endpoint

Through the native SMSGlobal API, this operation is `GET /v2/user/billing-details` (base URL `https://api.smsglobal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-billing-details.md) for the provider-specific parameters and requirements.

