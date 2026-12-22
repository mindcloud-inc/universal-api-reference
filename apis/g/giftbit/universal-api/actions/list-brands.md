# Giftbit: List Brands

Lists available reward brands in Giftbit.

```
POST https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/list-brands/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Giftbit `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/list-brands/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/list-brands/run', {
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
| `region` | number | no |  |
| `search` | string | no |  |
| `currencyIsoCode` | string | no |  |
| `embeddable` | boolean | no |  |
| `minPriceInCents` | number | no |  |
| `maxPriceInCents` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brands": [
        {}
      ],
      "info": {},
      "limit": 1,
      "number_of_results": 1,
      "offset": 1,
      "total_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brands` | array<object> |  |
| `info` | object |  |
| `limit` | number |  |
| `number_of_results` | number |  |
| `offset` | number |  |
| `total_count` | number |  |

## Native endpoint

Through the native Giftbit API, this operation is `GET /brands` (base URL `https://api-testbed.giftbit.com/papi/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-brands.md) for the provider-specific parameters and requirements.

