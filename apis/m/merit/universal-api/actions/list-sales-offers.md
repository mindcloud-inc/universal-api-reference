# Merit: List Sales Offers



```
POST https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-sales-offers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Merit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-sales-offers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "PeriodStart": "20260401",
    "PeriodEnd": "20260430"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-sales-offers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "PeriodStart": "20260401",
      "PeriodEnd": "20260430"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `PeriodStart` | string | yes | Start date in YYYYmmdd from Merit docs. Example: `20260401`. |
| `PeriodEnd` | string | yes | End date in YYYYmmdd from Merit docs. Example: `20260430`. |
| `DateType` | number | no | 0=document date, 1=changed date. Default: `0`. |
| `UnPaid` | boolean | no | Filter unpaid sales offers only. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CustomerId": "string",
      "CustomerName": "Ava Chen",
      "DocStatus": 1,
      "DocumentDate": "2026-05-07T12:00:00.000Z",
      "OfferNo": "string",
      "SIHId": "string",
      "TotalSum": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CustomerId` | string |  |
| `CustomerName` | string |  |
| `DocStatus` | number |  |
| `DocumentDate` | date |  |
| `OfferNo` | string |  |
| `SIHId` | string |  |
| `TotalSum` | number |  |

## Native endpoint

Through the native Merit API, this operation is `POST v2/getoffers` (base URL `https://aktiva.merit.ee/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sales-offers.md) for the provider-specific parameters and requirements.

