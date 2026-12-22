# redirect.pizza: Check Domain DNS



```
POST https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/check-domain-dns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a redirect.pizza `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/check-domain-dns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/check-domain-dns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the domain to check. |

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

Through the native redirect.pizza API, this operation is `POST /api/v1/domains/{id}/check-dns` (base URL `https://redirect.pizza`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-domain-dns.md) for the provider-specific parameters and requirements.

