# Fiscal Data Service: List Title XII Advance Records

Retrieves Title XII advance records from Fiscal Data Service.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-title-xii-advance-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiscal Data Service `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-title-xii-advance-records/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-title-xii-advance-records/run', {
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
      "interest_rate_pct": 1,
      "outstanding_advance_bal": 1,
      "record_date": "2026-05-07T12:00:00.000Z",
      "state_nm": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `interest_rate_pct` | number | Interest rate percent. |
| `outstanding_advance_bal` | number | Outstanding advance balance. |
| `record_date` | date | Record date. |
| `state_nm` | string | State or territory name. |

## Native endpoint

Through the native Fiscal Data Service API, this operation is `GET /v2/accounting/od/title_xii` (base URL `https://api.fiscaldata.treasury.gov/services/api/fiscal_service`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-title-xii-advance-records.md) for the provider-specific parameters and requirements.

