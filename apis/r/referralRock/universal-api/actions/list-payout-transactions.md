# Referral Rock: List Payout Transactions

Retrieves payout transactions from Referral Rock.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-payout-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Referral Rock `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-payout-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-payout-transactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recipientId` | string | no | The unique ID of the recipient of the payout transaction. |
| `transactionId` | string | no | The unique ID of the payout transaction. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "createDate": "2026-05-07T12:00:00.000Z",
      "externalIdentifier": "string",
      "id": "string",
      "recipientId": "string",
      "status": "string",
      "transactionDestination": "string",
      "transactionType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `createDate` | date |  |
| `externalIdentifier` | string |  |
| `id` | string |  |
| `recipientId` | string |  |
| `status` | string |  |
| `transactionDestination` | string |  |
| `transactionType` | string |  |

## Native endpoint

Through the native Referral Rock API, this operation is `GET /api/payouts/transactions` (base URL `https://api.referralrock.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payout-transactions.md) for the provider-specific parameters and requirements.

