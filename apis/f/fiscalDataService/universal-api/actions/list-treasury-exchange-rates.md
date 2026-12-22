# Fiscal Data Service: List Treasury Exchange Rates

Retrieves Treasury exchange rates from Fiscal Data Service.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-treasury-exchange-rates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiscal Data Service `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-treasury-exchange-rates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiscalDataService/actions/list-treasury-exchange-rates/run', {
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
      "country_currency_desc": "string",
      "effective_date": "2026-05-07T12:00:00.000Z",
      "exchange_rate": 1,
      "record_date": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country_currency_desc` | string | Country and currency description. |
| `effective_date` | date | Effective date. |
| `exchange_rate` | number | Exchange rate to the U.S. dollar. |
| `record_date` | date | Record date. |

## Native endpoint

Through the native Fiscal Data Service API, this operation is `GET /v1/accounting/od/rates_of_exchange` (base URL `https://api.fiscaldata.treasury.gov/services/api/fiscal_service`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-treasury-exchange-rates.md) for the provider-specific parameters and requirements.

