# Implisense: Get Company Financials By Lookup

Finds company financials in Implisense API by lookup.

```
POST https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-financials-by-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Implisense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-financials-by-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-financials-by-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Known company text, for example a company name and city. |
| `name` | string | no | Official company name. |
| `city` | string | no | City of the company headquarters. |
| `active` | boolean | no | Return only companies that are still active. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accruals": [
        {}
      ],
      "balanceSheetTotal": [
        {}
      ],
      "cashAndCashEquivalents": [
        {}
      ],
      "currentAssets": [
        {}
      ],
      "equity": [
        {}
      ],
      "fixedAssets": [
        {}
      ],
      "id": "string",
      "netIncome": [
        {}
      ],
      "numberOfEmployees": [
        {}
      ],
      "obligations": [
        {}
      ],
      "receivables": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accruals` | array<object> |  |
| `balanceSheetTotal` | array<object> |  |
| `cashAndCashEquivalents` | array<object> |  |
| `currentAssets` | array<object> |  |
| `equity` | array<object> |  |
| `fixedAssets` | array<object> |  |
| `id` | string |  |
| `netIncome` | array<object> |  |
| `numberOfEmployees` | array<object> |  |
| `obligations` | array<object> |  |
| `receivables` | array<object> |  |

## Native endpoint

Through the native Implisense API, this operation is `POST /companies/financials` (base URL `https://german-company-data.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-financials-by-lookup.md) for the provider-specific parameters and requirements.

