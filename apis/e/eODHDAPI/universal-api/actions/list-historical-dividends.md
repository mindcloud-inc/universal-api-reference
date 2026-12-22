# EODHD: List Historical Dividends

Retrieves historical dividends for a symbol from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-historical-dividends/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-historical-dividends/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "AAPL.US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-historical-dividends/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "AAPL.US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | yes | EODHD ticker in `{symbol}.{exchange}` format, such as `AAPL.US`. Example: `AAPL.US`. |
| `from` | date | no | Start date in `YYYY-MM-DD` format. Example: `2000-01-01`. |
| `to` | date | no | End date in `YYYY-MM-DD` format. Example: `2025-12-31`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "declarationDate": "2026-05-07T12:00:00.000Z",
      "paymentDate": "2026-05-07T12:00:00.000Z",
      "period": "string",
      "recordDate": "2026-05-07T12:00:00.000Z",
      "unadjustedValue": 1,
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string | Dividend currency. |
| `date` | date | Dividend date. |
| `declarationDate` | date | Declaration date. |
| `paymentDate` | date | Payment date. |
| `period` | string | Dividend period. |
| `recordDate` | date | Record date. |
| `unadjustedValue` | number | Unadjusted dividend value. |
| `value` | number | Dividend value. |

## Native endpoint

Through the native EODHD API, this operation is `GET /div/{symbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-historical-dividends.md) for the provider-specific parameters and requirements.

