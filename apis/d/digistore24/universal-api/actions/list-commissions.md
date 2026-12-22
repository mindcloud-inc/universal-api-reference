# Digistore24: List Commissions

Retrieves a list of commission amounts from Digistore24.

```
POST https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/list-commissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digistore24 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/list-commissions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/list-commissions/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | no | Start date/time |
| `to` | string | no | End date/time |
| `pageNo` | number | no | Page number |
| `pageSize` | number | no | Page size |
| `transactionType` | string | no | Transaction type |
| `commissionType` | string | no | Commission type |
| `purchaseId` | string | no | Purchase ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "id": 1,
      "purchaseId": "string",
      "reason": "string",
      "schedulePayoutAt": "2026-05-07T12:00:00.000Z",
      "transactionId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number | Commission amount |
| `createdAt` | date | Creation timestamp |
| `currency` | string | Currency code |
| `id` | number | Commission ID |
| `purchaseId` | string | Purchase ID |
| `reason` | string | Commission reason |
| `schedulePayoutAt` | date | Scheduled payout date |
| `transactionId` | number | Transaction ID |

## Native endpoint

Through the native Digistore24 API, this operation is `GET /listCommissions` (base URL `https://www.digistore24.com/api/call`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-commissions.md) for the provider-specific parameters and requirements.

