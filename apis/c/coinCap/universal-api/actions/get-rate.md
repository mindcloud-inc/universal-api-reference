# CoinCap: Get Rate

Retrieves a conversion rate from CoinCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/get-rate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/get-rate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "united-states-dollar"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/get-rate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "united-states-dollar"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | The rate slug to retrieve. Example: `united-states-dollar`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currencySymbol": "string",
      "id": "string",
      "rateUsd": "string",
      "symbol": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currencySymbol` | string |  |
| `id` | string |  |
| `rateUsd` | string |  |
| `symbol` | string |  |
| `type` | string |  |

## Native endpoint

Through the native CoinCap API, this operation is `GET /rates/:slug` (base URL `https://rest.coincap.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rate.md) for the provider-specific parameters and requirements.

