# ValidaCFDI: Test API Connection

Tests the API connection in ValidaCFDI.

```
POST https://connect.mindcloud.co/v2/universal/apps/validaCFDI/actions/test-api-connection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ValidaCFDI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/validaCFDI/actions/test-api-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/validaCFDI/actions/test-api-connection/run', {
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
      "authenticated": true,
      "email": "ava@example.com",
      "fullName": "Ava Chen",
      "message": "string",
      "planTier": "string",
      "userId": 1,
      "validationsRemaining": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticated` | boolean |  |
| `email` | string |  |
| `fullName` | string |  |
| `message` | string |  |
| `planTier` | string |  |
| `userId` | number |  |
| `validationsRemaining` | number |  |

## Native endpoint

Through the native ValidaCFDI API, this operation is `GET /zapier/test` (base URL `https://api.valida-cfdi.com.mx/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-api-connection.md) for the provider-specific parameters and requirements.

