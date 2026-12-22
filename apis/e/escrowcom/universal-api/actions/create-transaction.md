# Escrow.com: Create Transaction

Creates a new transaction in Escrow.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/create-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Escrow.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/create-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "currency": "string",
    "description": "string",
    "items[]": [
      {}
    ],
    "parties[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/create-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "currency": "string",
      "description": "string",
      "items[]": [{}],
      "parties[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currency` | string | yes | Transaction currency, such as usd. |
| `description` | string | yes | Transaction description. |
| `items[]` | array<object> | yes | Transaction items array. |
| `parties[]` | array<object> | yes | Transaction parties array. |
| `reference` | string | no | Optional external reference for lookup through Get Transaction by Reference. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "closeDate": "2026-05-07T12:00:00.000Z",
      "creationDate": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "description": "string",
      "id": 1,
      "isCancelled": true,
      "items": [
        {}
      ],
      "parties": [
        {}
      ],
      "partnerId": 1,
      "reference": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `closeDate` | date | Transaction close timestamp when available. |
| `creationDate` | date | Transaction creation timestamp. |
| `currency` | string | Transaction currency code. |
| `description` | string | Transaction description. |
| `id` | number | Escrow.com transaction ID. |
| `isCancelled` | boolean | Whether the transaction has been cancelled. |
| `items` | array<object> | Items or milestones included in the transaction. |
| `parties` | array<object> | Parties participating in the transaction. |
| `partnerId` | number | Partner identifier associated with the transaction. |
| `reference` | string | External reference supplied for the transaction. |

## Native endpoint

Through the native Escrow.com API, this operation is `POST /transaction` (base URL `https://api.escrow-sandbox.com/2017-09-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-transaction.md) for the provider-specific parameters and requirements.

