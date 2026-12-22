# Simpro: List Catalogs



```
POST https://connect.mindcloud.co/v2/universal/apps/simpro/actions/list-catalogs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simpro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpro/actions/list-catalogs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpro/actions/list-catalogs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | yes | The Simpro company ID. Example: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Ava Chen",
      "partNo": "string",
      "splitPrice": 1,
      "splitPriceEx": 1,
      "splitPriceInc": 1,
      "tradePrice": 1,
      "tradePriceEx": 1,
      "tradePriceInc": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `name` | string |  |
| `partNo` | string |  |
| `splitPrice` | number |  |
| `splitPriceEx` | number |  |
| `splitPriceInc` | number |  |
| `tradePrice` | number |  |
| `tradePriceEx` | number |  |
| `tradePriceInc` | number |  |

## Native endpoint

Through the native Simpro API, this operation is `GET /companies/:companyId/catalogs/` (base URL `{{credentials.buildUrl}}/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-catalogs.md) for the provider-specific parameters and requirements.

