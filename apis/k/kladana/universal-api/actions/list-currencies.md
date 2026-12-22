# Kladana: List Currencies

Lists currencies in your Kladana account.

```
POST https://connect.mindcloud.co/v2/universal/apps/kladana/actions/list-currencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kladana `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kladana/actions/list-currencies/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kladana/actions/list-currencies/run', {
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
      "archived": true,
      "code": "string",
      "default": true,
      "fullName": "Ava Chen",
      "id": "string",
      "indirect": true,
      "isoCode": "string",
      "meta": {},
      "multiplicity": 1,
      "name": "Ava Chen",
      "rate": 1,
      "system": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the currency is archived. |
| `code` | string | Currency code. |
| `default` | boolean | Whether this is the default currency. |
| `fullName` | string | Full currency name. |
| `id` | string | Currency UUID. |
| `indirect` | boolean | Whether the rate is indirect. |
| `isoCode` | string | ISO currency code. |
| `meta` | object | Kladana metadata reference. |
| `multiplicity` | number | Currency multiplicity. |
| `name` | string | Currency name. |
| `rate` | number | Currency rate. |
| `system` | boolean | Whether the currency is system-defined. |

## Native endpoint

Through the native Kladana API, this operation is `GET /entity/currency/` (base URL `https://api.kladana.com/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-currencies.md) for the provider-specific parameters and requirements.

