# Yay.com: List Reseller Addresses

Retrieves reseller addresses from Yay.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/yaycom/actions/list-reseller-addresses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yay.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yaycom/actions/list-reseller-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yaycom/actions/list-reseller-addresses/run', {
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
      "city": "string",
      "countryCode": "string",
      "displayName": "Ava Chen",
      "isDefault": true,
      "state": "string",
      "streetOne": "string",
      "uuid": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `countryCode` | string |  |
| `displayName` | string |  |
| `isDefault` | boolean |  |
| `state` | string |  |
| `streetOne` | string |  |
| `uuid` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native Yay.com API, this operation is `GET /account/reseller-address` (base URL `https://api.yay.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reseller-addresses.md) for the provider-specific parameters and requirements.

