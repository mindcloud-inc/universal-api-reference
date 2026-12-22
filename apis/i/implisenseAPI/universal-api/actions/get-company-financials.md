# Implisense: Get Company Financials

Retrieves company financials from Implisense API.

```
POST https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-financials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Implisense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-financials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-financials/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Implisense company identifier, for example DEVFCLQFW054. |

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

Through the native Implisense API, this operation is `GET /companies/:id/financials` (base URL `https://german-company-data.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-financials.md) for the provider-specific parameters and requirements.

