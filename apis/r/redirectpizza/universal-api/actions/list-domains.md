# redirect.pizza: List Domains



```
POST https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/list-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a redirect.pizza `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/list-domains/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/list-domains/run', {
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
      "createdAt": "string",
      "dns": {},
      "fqdn": "string",
      "hsts": true,
      "id": 1,
      "isRootDomain": true,
      "preventForeignEmbedding": true,
      "referrerPolicy": "string",
      "ssl": {},
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `dns` | object |  |
| `fqdn` | string |  |
| `hsts` | boolean |  |
| `id` | number |  |
| `isRootDomain` | boolean |  |
| `preventForeignEmbedding` | boolean |  |
| `referrerPolicy` | string |  |
| `ssl` | object |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native redirect.pizza API, this operation is `GET /api/v1/domains` (base URL `https://redirect.pizza`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-domains.md) for the provider-specific parameters and requirements.

