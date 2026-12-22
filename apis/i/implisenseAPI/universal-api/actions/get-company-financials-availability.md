# Implisense: Get Company Financials Availability

Retrieves available financial years from Implisense API.

```
POST https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-financials-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Implisense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-financials-availability/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-financials-availability/run', {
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
        1
      ],
      "balanceSheetTotal": [
        1
      ],
      "cashAndCashEquivalents": [
        1
      ],
      "currentAssets": [
        1
      ],
      "equity": [
        1
      ],
      "fixedAssets": [
        1
      ],
      "id": "string",
      "netIncome": [
        1
      ],
      "numberOfEmployees": [
        1
      ],
      "obligations": [
        1
      ],
      "receivables": [
        1
      ],
      "revenue": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accruals` | array<number> |  |
| `balanceSheetTotal` | array<number> |  |
| `cashAndCashEquivalents` | array<number> |  |
| `currentAssets` | array<number> |  |
| `equity` | array<number> |  |
| `fixedAssets` | array<number> |  |
| `id` | string |  |
| `netIncome` | array<number> |  |
| `numberOfEmployees` | array<number> |  |
| `obligations` | array<number> |  |
| `receivables` | array<number> |  |
| `revenue` | array<number> |  |

## Native endpoint

Through the native Implisense API, this operation is `GET /companies/:id/financials/exists` (base URL `https://german-company-data.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-financials-availability.md) for the provider-specific parameters and requirements.

