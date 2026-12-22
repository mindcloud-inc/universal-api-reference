# LoginRadius: Change Phone Number

Updates a phone number in LoginRadius.

```
POST https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/change-phone-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoginRadius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/change-phone-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accessToken": "seeded-access-token",
    "phone": "+15551234567"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/change-phone-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accessToken": "seeded-access-token",
      "phone": "+15551234567"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accessToken` | string | yes | Access Token of the user. Example: `seeded-access-token`. |
| `phone` | string | yes | New phone number. Example: `+15551234567`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native LoginRadius API returns.

## Native endpoint

Through the native LoginRadius API, this operation is `PUT /identity/v2/auth/phone` (base URL `https://api.loginradius.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/change-phone-number.md) for the provider-specific parameters and requirements.

