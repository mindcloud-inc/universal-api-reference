# Fiscal Data Service: List Daily Treasury Deposits and Withdrawals

Retrieves daily Treasury deposits and withdrawals from Fiscal Data Service.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-daily-treasury-deposits-and-withdrawals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiscal Data Service `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-daily-treasury-deposits-and-withdrawals/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-daily-treasury-deposits-and-withdrawals/run', {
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
      "account_type": "string",
      "record_date": "2026-05-07T12:00:00.000Z",
      "transaction_today_amt": 1,
      "transaction_type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_type` | string | Account type. |
| `record_date` | date | Record date. |
| `transaction_today_amt` | number | Transaction amount today. |
| `transaction_type` | string | Transaction type. |

## Native endpoint

Through the native Fiscal Data Service API, this operation is `GET /v1/accounting/dts/deposits_withdrawals_operating_cash` (base URL `https://api.fiscaldata.treasury.gov/services/api/fiscal_service`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-daily-treasury-deposits-and-withdrawals.md) for the provider-specific parameters and requirements.

