# Rillion Prime Web Service: List Company Data

List configuration data for one company in Rillion Prime.

```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-company-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Web Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-company-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "company": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-company-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "company": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `company` | list<string> | yes | Company ID to read. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allocationSetting": "string",
      "arrivalType": "string",
      "baseCurrency": "string",
      "calculateVATAmountOnCostRow": "string",
      "company": "string",
      "erp": "string",
      "invoiceSeries": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allocationSetting` | string |  |
| `arrivalType` | string |  |
| `baseCurrency` | string | Accounting currency code. |
| `calculateVATAmountOnCostRow` | string |  |
| `company` | string | Company ID. |
| `erp` | string | ERP identifier configured for the company. |
| `invoiceSeries` | string | Invoice series used by the company. |
| `name` | string | Company name. |

## Native endpoint

Through the native Rillion Prime Web Service API, this operation is `POST` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-data.md) for the provider-specific parameters and requirements.

