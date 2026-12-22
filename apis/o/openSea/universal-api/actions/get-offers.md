# OpenSea: Get Item Offers



```
POST https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-offers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenSea `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-offers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chain": "string",
    "protocol": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-offers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chain": "string",
      "protocol": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chain` | string | yes | The blockchain on which to filter the results |
| `chainChain` | string | no | The blockchain on which to filter the results |
| `protocol` | string | yes | Protocol name (e.g. 'seaport') |
| `assetContractAddress` | string | no |  |
| `tokenIds[]` | array<string> | no | Accepts multiple values in one string, delimited by `,`. |
| `tokenIds[]` | array<string> | no | Accepts multiple values in one string, delimited by `,`. |
| `maker` | string | no |  |
| `orderDirection` | string | no |  |
| `orderBy` | string | no |  |
| `listedBefore` | string | no |  |
| `listedAfter` | string | no |  |
| `paymentTokenAddress` | string | no |  |
| `limit` | number | no | Number of items to return per page |
| `cursorValue` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object |  |

## Native endpoint

Through the native OpenSea API, this operation is `GET /api/v2/orders/{chain}/{protocol}/offers` (base URL `https://api.opensea.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-offers.md) for the provider-specific parameters and requirements.

