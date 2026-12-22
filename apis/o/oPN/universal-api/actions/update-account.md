# OPN: Update Account

Updates existing account details in OPN.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/update-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/update-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/update-account/run', {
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
      "api_version": "string",
      "chain_enabled": true,
      "country": "string",
      "currency": "string",
      "email": "ava@example.com",
      "id": "string",
      "livemode": true,
      "location": "string",
      "object": "string",
      "webhook_uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_version` | string |  |
| `chain_enabled` | boolean |  |
| `country` | string |  |
| `currency` | string |  |
| `email` | string |  |
| `id` | string |  |
| `livemode` | boolean |  |
| `location` | string |  |
| `object` | string |  |
| `webhook_uri` | string |  |

## Native endpoint

Through the native OPN API, this operation is `PATCH /account` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-account.md) for the provider-specific parameters and requirements.

