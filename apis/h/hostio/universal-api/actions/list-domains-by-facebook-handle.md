# Host.io: List Domains by Facebook Handle

Finds domains in Host.io by Facebook handle.

```
POST https://connect.mindcloud.co/v2/universal/apps/hostio/actions/list-domains-by-facebook-handle/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Host.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hostio/actions/list-domains-by-facebook-handle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "value": "spacenewsx"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hostio/actions/list-domains-by-facebook-handle/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "value": "spacenewsx"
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
| `value` | string | yes | Facebook handle to search for. Default: `spacenewsx`. Example: `spacenewsx`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domains": [
        "string"
      ],
      "facebook": "string",
      "page": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domains` | array<string> | Domains associated with the Facebook handle. |
| `facebook` | string | Facebook handle used for the lookup. |
| `page` | number | Current result page. |
| `total` | number | Total matching domains reported by Host.io. |

## Native endpoint

Through the native Host.io API, this operation is `GET /domains/facebook/:value` (base URL `https://host.io/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-domains-by-facebook-handle.md) for the provider-specific parameters and requirements.

