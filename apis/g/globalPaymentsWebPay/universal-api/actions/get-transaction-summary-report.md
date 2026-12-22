# Global Payments WebPay: Get Transaction Summary Report

Retrieves a transaction summary report from Global Payments WebPay.

```
POST https://connect.mindcloud.co/v2/universal/apps/globalPaymentsWebPay/actions/get-transaction-summary-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Global Payments WebPay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalPaymentsWebPay/actions/get-transaction-summary-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/globalPaymentsWebPay/actions/get-transaction-summary-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "account_name": "Ava Chen",
      "current_page_size": 1,
      "merchant_id": "string",
      "paging": {
        "page": 1,
        "page_size": 1
      },
      "reports": [
        {
          "summary": {
            "sales": {
              "amount": "string",
              "count": 1
            }
          },
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_name` | string |  |
| `current_page_size` | number |  |
| `merchant_id` | string |  |
| `paging.page` | number |  |
| `paging.page_size` | number |  |
| `reports[].summary.sales.amount` | string |  |
| `reports[].summary.sales.count` | number |  |
| `reports[].type` | string |  |

## Native endpoint

Through the native Global Payments WebPay API, this operation is `GET /reports` (base URL `https://apis.globalpay.com/ucp`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-transaction-summary-report.md) for the provider-specific parameters and requirements.

