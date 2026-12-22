# Data8: Validate Bank Account

Validates a bank account with Data8.

```
POST https://connect.mindcloud.co/v2/universal/apps/data8/actions/validate-bank-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Data8 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/data8/actions/validate-bank-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sortCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/data8/actions/validate-bank-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sortCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sortCode` | string | yes | The sort code to validate. |
| `bankAccountNumber` | string | no | The optional account number to validate. |
| `options` | object | no | Optional settings that control bank validation behavior. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AccountNumber": "string",
      "Address": {
        "RawAddress": {
          "Postcode": "string"
        }
      },
      "BICCode": "string",
      "BranchName": "Ava Chen",
      "FullBankName": "Ava Chen",
      "SortCode": "string",
      "Status": {
        "CreditsRemaining": 1,
        "ErrorMessage": "string",
        "Success": true
      },
      "Valid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AccountNumber` | string |  |
| `Address.RawAddress.Postcode` | string |  |
| `BICCode` | string |  |
| `BranchName` | string |  |
| `FullBankName` | string |  |
| `SortCode` | string |  |
| `Status.CreditsRemaining` | number |  |
| `Status.ErrorMessage` | string |  |
| `Status.Success` | boolean |  |
| `Valid` | string |  |

## Native endpoint

Through the native Data8 API, this operation is `POST /BankAccountValidation/IsValid.json` (base URL `https://webservices.data-8.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-bank-account.md) for the provider-specific parameters and requirements.

