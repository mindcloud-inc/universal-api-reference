# Turis: Update Delivery

Updates an existing delivery in Turis.

```
POST https://connect.mindcloud.co/v2/universal/apps/turis/actions/update-delivery/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Turis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/turis/actions/update-delivery/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/turis/actions/update-delivery/run', {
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
      "companyId": 1,
      "companyName": "Ava Chen",
      "country": "string",
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "locationName": "Ava Chen",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `city` | string |  |
| `companyId` | number |  |
| `companyName` | string |  |
| `country` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `locationName` | string |  |
| `zipCode` | string |  |

## Native endpoint

Through the native Turis API, this operation is `PATCH /api/public/v1/deliveries/:delivery` (base URL `https://{{credentials.tenant}}.turis.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-delivery.md) for the provider-specific parameters and requirements.

