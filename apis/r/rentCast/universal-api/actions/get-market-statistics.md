# RentCast: Get Market Statistics

Retrieves market statistics from RentCast for a ZIP code.

```
POST https://connect.mindcloud.co/v2/universal/apps/rentCast/actions/get-market-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RentCast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentCast/actions/get-market-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zipCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentCast/actions/get-market-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "zipCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `zipCode` | string | yes | A valid 5-digit US zip code. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataType` | list<string> | no | The type of aggregate market data to retrieve. One of: `All`, `Rental`, `Sale`. |
| `historyRange` | number | no | The number of months of historical market data to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "rentalData": {},
      "saleData": {},
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `rentalData` | object |  |
| `saleData` | object |  |
| `zipCode` | string |  |

## Native endpoint

Through the native RentCast API, this operation is `GET /markets` (base URL `https://api.rentcast.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-market-statistics.md) for the provider-specific parameters and requirements.

