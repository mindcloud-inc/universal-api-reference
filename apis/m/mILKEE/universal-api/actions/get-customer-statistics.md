# MILKEE: Get Customer Statistics

Retrieves customer statistics from MILKEE.

```
POST https://connect.mindcloud.co/v2/universal/apps/mILKEE/actions/get-customer-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MILKEE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mILKEE/actions/get-customer-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "4640",
    "customerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mILKEE/actions/get-customer-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "4640",
      "customerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | yes | The numeric MILKEE company ID used in the request path. Default: `4640`. |
| `customerId` | string | yes | The numeric MILKEE customer ID used in the request path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billability": 1,
      "expenses": "string",
      "hoursBillable": "string",
      "hoursNonBillable": "string",
      "hoursOpen": "string",
      "hoursTotal": "string",
      "income": "string",
      "profit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billability` | number |  |
| `expenses` | string |  |
| `hoursBillable` | string |  |
| `hoursNonBillable` | string |  |
| `hoursOpen` | string |  |
| `hoursTotal` | string |  |
| `income` | string |  |
| `profit` | string |  |

## Native endpoint

Through the native MILKEE API, this operation is `GET /companies/:companyId/customers/:customerId/statistics` (base URL `https://app.milkee.ch/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-statistics.md) for the provider-specific parameters and requirements.

