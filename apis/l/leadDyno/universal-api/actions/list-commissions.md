# LeadDyno: List Commissions

Retrieves commissions from your LeadDyno account.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/list-commissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LeadDyno `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/list-commissions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/list-commissions/run', {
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
      "commissions": [
        {}
      ],
      "page": 1,
      "per_page": 1,
      "total_entries": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commissions` | array<object> |  |
| `page` | number |  |
| `per_page` | number |  |
| `total_entries` | number |  |

## Native endpoint

Through the native LeadDyno API, this operation is `GET /commissions` (base URL `https://api.leaddyno.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-commissions.md) for the provider-specific parameters and requirements.

