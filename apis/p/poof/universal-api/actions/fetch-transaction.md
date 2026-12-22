# Poof: Fetch Transaction

Retrieves a transaction record from Poof.

```
POST https://connect.mindcloud.co/v2/universal/apps/poof/actions/fetch-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Poof `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poof/actions/fetch-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transaction": "13f5d844"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/poof/actions/fetch-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transaction": "13f5d844"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transaction` | string | yes | Transaction identifier. Default: `13f5d844`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": "string",
      "currency": "string",
      "date": "string",
      "email": "ava@example.com",
      "items": "string",
      "metadata": {},
      "name": "Ava Chen",
      "note": "string",
      "paid": "string",
      "paymentId": "string",
      "paymentMethod": "string",
      "quantities": "string",
      "streetAddress": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `currency` | string |  |
| `date` | string |  |
| `email` | string |  |
| `items` | string |  |
| `metadata` | object |  |
| `name` | string |  |
| `note` | string |  |
| `paid` | string |  |
| `paymentId` | string |  |
| `paymentMethod` | string |  |
| `quantities` | string |  |
| `streetAddress` | string |  |

## Native endpoint

Through the native Poof API, this operation is `POST https://www.poof.io/api/v1/transaction` (base URL `https://www.poof.io/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-transaction.md) for the provider-specific parameters and requirements.

