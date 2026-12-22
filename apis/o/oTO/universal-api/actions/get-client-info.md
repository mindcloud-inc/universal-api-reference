# OTO: Get Client Info

Retrieves client information from the OTO API.

```
POST https://connect.mindcloud.co/v2/universal/apps/oTO/actions/get-client-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OTO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oTO/actions/get-client-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oTO/actions/get-client-info/run', {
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
      "email": "ava@example.com",
      "name": "Ava Chen",
      "packageType": "string",
      "phone": "string",
      "remainingCredit": 1,
      "success": true,
      "validityDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `name` | string |  |
| `packageType` | string |  |
| `phone` | string |  |
| `remainingCredit` | number |  |
| `success` | boolean |  |
| `validityDate` | string |  |

## Native endpoint

Through the native OTO API, this operation is `GET /clientInfo` (base URL `https://api.tryoto.com/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client-info.md) for the provider-specific parameters and requirements.

