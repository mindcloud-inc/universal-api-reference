# AdvantShop: List Bonus Card Transactions

Retrieves bonus card transactions from AdvantShop.

```
POST https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/list-bonus-card-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AdvantShop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/list-bonus-card-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/list-bonus-card-transactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Bonus card number from AdvantShop. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "basis": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `basis` | string |  |
| `date` | date |  |
| `id` | number |  |
| `type` | string |  |

## Native endpoint

Through the native AdvantShop API, this operation is `GET /bonus-cards/{id}/transactions` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bonus-card-transactions.md) for the provider-specific parameters and requirements.

