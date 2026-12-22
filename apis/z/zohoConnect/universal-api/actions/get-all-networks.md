# Zoho Connect: Get All Networks

Retrieves all networks from Zoho Connect.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-all-networks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-all-networks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-all-networks/run', {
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
      "id": "string",
      "isDefault": "string",
      "logoUrl": "https://example.com",
      "name": "Ava Chen",
      "soid": "string",
      "url": "https://example.com",
      "zoid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `isDefault` | string |  |
| `logoUrl` | string |  |
| `name` | string |  |
| `soid` | string |  |
| `url` | string |  |
| `zoid` | string |  |

## Native endpoint

Through the native Zoho Connect API, this operation is `GET /pulse/api/allScopes` (base URL `https://connect.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-networks.md) for the provider-specific parameters and requirements.

