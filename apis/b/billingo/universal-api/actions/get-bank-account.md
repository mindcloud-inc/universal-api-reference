# Billingo: Get Bank Account

Retrieves a bank account from Billingo.

```
POST https://connect.mindcloud.co/v2/universal/apps/billingo/actions/get-bank-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billingo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/get-bank-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billingo/actions/get-bank-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Billingo bank account ID from the path. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account_number": "string",
      "account_number_iban": "string",
      "currency": "string",
      "id": 1,
      "name": "Ava Chen",
      "need_qr": true,
      "swift": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_number` | string |  |
| `account_number_iban` | string |  |
| `currency` | string |  |
| `id` | number |  |
| `name` | string |  |
| `need_qr` | boolean |  |
| `swift` | string |  |

## Native endpoint

Through the native Billingo API, this operation is `GET /bank-accounts/:id` (base URL `https://api.billingo.hu/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bank-account.md) for the provider-specific parameters and requirements.

