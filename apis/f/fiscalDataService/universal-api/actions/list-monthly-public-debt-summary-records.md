# Fiscal Data Service: List Monthly Public Debt Summary Records

Retrieves monthly public debt summary records from Fiscal Data Service.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-monthly-public-debt-summary-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiscal Data Service `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-monthly-public-debt-summary-records/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-monthly-public-debt-summary-records/run', {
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
      "debt_held_public_mil_amt": 1,
      "intragov_hold_mil_amt": 1,
      "record_date": "2026-05-07T12:00:00.000Z",
      "total_mil_amt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `debt_held_public_mil_amt` | number | Debt held by the public in millions. |
| `intragov_hold_mil_amt` | number | Intragovernmental holdings in millions. |
| `record_date` | date | Record date. |
| `total_mil_amt` | number | Total amount in millions. |

## Native endpoint

Through the native Fiscal Data Service API, this operation is `GET /v1/debt/mspd/mspd_table_1` (base URL `https://api.fiscaldata.treasury.gov/services/api/fiscal_service`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-monthly-public-debt-summary-records.md) for the provider-specific parameters and requirements.

