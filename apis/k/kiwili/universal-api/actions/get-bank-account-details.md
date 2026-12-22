# Kiwili: Get Bank Account Details

Retrieves details for a bank account in Kiwili.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-bank-account-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwili `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-bank-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bank_account_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-bank-account-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bank_account_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bank_account_id` | string | yes | The Kiwili bank account ID. Use the string 0 for the default record when needed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AccountNumber": "string",
      "BankNumber": "string",
      "BranchNumber": "string",
      "Currency": "string",
      "Id": 1,
      "IsActive": true,
      "Name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AccountNumber` | string |  |
| `BankNumber` | string |  |
| `BranchNumber` | string |  |
| `Currency` | string |  |
| `Id` | number |  |
| `IsActive` | boolean |  |
| `Name` | string |  |

## Native endpoint

Through the native Kiwili API, this operation is `GET /bankaccount/:bank_account_id` (base URL `https://mindcloud.kiwili.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bank-account-details.md) for the provider-specific parameters and requirements.

