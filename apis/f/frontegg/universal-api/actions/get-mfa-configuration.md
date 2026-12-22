# Frontegg: Get MFA Configuration

Retrieves MFA configuration for your Frontegg environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/get-mfa-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frontegg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/get-mfa-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/get-mfa-configuration/run', {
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
      "authenticationApp": {
        "active": true,
        "serviceName": "Ava Chen"
      },
      "email": {
        "active": true,
        "sender": "ava@example.com",
        "tokenLifetimeSeconds": 1
      },
      "sms": {
        "active": true,
        "tokenLifetimeSeconds": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticationApp.active` | boolean |  |
| `authenticationApp.serviceName` | string |  |
| `email.active` | boolean |  |
| `email.sender` | string |  |
| `email.tokenLifetimeSeconds` | number |  |
| `sms.active` | boolean |  |
| `sms.tokenLifetimeSeconds` | number |  |

## Native endpoint

Through the native Frontegg API, this operation is `GET /identity/resources/configurations/v1/mfa` (base URL `https://api.frontegg.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-mfa-configuration.md) for the provider-specific parameters and requirements.

