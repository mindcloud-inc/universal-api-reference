# Financial Modeling Prep: Get Company Profile

Retrieves a company profile from Financial Modeling Prep.

```
POST https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/get-company-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Financial Modeling Prep `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/get-company-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "AAPL"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/get-company-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "AAPL"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | yes | Stock ticker symbol, such as AAPL. Example: `AAPL`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyName": "Ava Chen",
      "description": "string",
      "industry": "string",
      "isActivelyTrading": true,
      "marketCap": 1,
      "price": 1,
      "sector": "string",
      "symbol": "string",
      "website": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyName` | string |  |
| `description` | string |  |
| `industry` | string |  |
| `isActivelyTrading` | boolean |  |
| `marketCap` | number |  |
| `price` | number |  |
| `sector` | string |  |
| `symbol` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Financial Modeling Prep API, this operation is `GET /profile` (base URL `https://financialmodelingprep.com/stable`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-profile.md) for the provider-specific parameters and requirements.

