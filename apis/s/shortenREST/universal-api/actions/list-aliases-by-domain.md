# Shorten.REST: List Aliases by Domain

Retrieves aliases from Shorten.REST for a specific domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/shortenREST/actions/list-aliases-by-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shorten.REST `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortenREST/actions/list-aliases-by-domain/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shortenREST/actions/list-aliases-by-domain/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainName` | string | no | The domain name to get aliases for, without http/https or trailing slash. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aliasName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aliasName` | string | Alias name returned from the mapped aliases list. |

## Native endpoint

Through the native Shorten.REST API, this operation is `GET /aliases/all` (base URL `https://api.shorten.rest`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-aliases-by-domain.md) for the provider-specific parameters and requirements.

