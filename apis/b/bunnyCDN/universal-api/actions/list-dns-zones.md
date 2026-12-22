# BunnyCDN: List DNS Zones

Retrieves all DNS zones from BunnyCDN.

```
POST https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/list-dns-zones/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BunnyCDN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/list-dns-zones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/list-dns-zones/run', {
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
      "CurrentPage": 1,
      "HasMoreItems": true,
      "Items": [
        {}
      ],
      "TotalItems": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CurrentPage` | number | Current page number. |
| `HasMoreItems` | boolean | Whether more DNS zones are available. |
| `Items` | array<object> | Paginated DNS zone records. |
| `TotalItems` | number | Total number of DNS zones. |

## Native endpoint

Through the native BunnyCDN API, this operation is `GET /dnszone` (base URL `https://api.bunny.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dns-zones.md) for the provider-specific parameters and requirements.

