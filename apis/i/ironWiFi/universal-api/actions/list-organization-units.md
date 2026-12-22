# IronWiFi: List Organization Units

Retrieves organization units from IronWiFi.

```
POST https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/list-organization-units/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IronWiFi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/list-organization-units/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/list-organization-units/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "embedded": {},
      "page": 1,
      "pageCount": 1,
      "pageSize": 1,
      "totalItems": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `embedded` | object | HAL embedded collection payload returned by IronWiFi for this resource list. |
| `page` | number | Current page number returned by IronWiFi. |
| `pageCount` | number | Total number of pages available for this result set. |
| `pageSize` | number | Number of records included per page. |
| `totalItems` | number | Total number of records available across all pages. |

## Native endpoint

Through the native IronWiFi API, this operation is `GET /orgunits` (base URL `https://console.ironwifi.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-organization-units.md) for the provider-specific parameters and requirements.

