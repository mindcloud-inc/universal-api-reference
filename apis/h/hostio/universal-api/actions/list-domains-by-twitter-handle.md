# Host.io: List Domains by Twitter Handle

Finds domains in Host.io by Twitter handle.

```
POST https://connect.mindcloud.co/v2/universal/apps/hostio/actions/list-domains-by-twitter-handle/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Host.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hostio/actions/list-domains-by-twitter-handle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "value": "elonmusk"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hostio/actions/list-domains-by-twitter-handle/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "value": "elonmusk"
    },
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
| `value` | string | yes | Twitter handle to search for. Default: `elonmusk`. Example: `elonmusk`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domains": [
        "string"
      ],
      "page": 1,
      "total": 1,
      "twitter": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domains` | array<string> | Domains associated with the Twitter handle. |
| `page` | number | Current result page. |
| `total` | number | Total matching domains reported by Host.io. |
| `twitter` | string | Twitter handle used for the lookup. |

## Native endpoint

Through the native Host.io API, this operation is `GET /domains/twitter/:value` (base URL `https://host.io/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-domains-by-twitter-handle.md) for the provider-specific parameters and requirements.

