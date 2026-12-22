# Loqate: Validate Bank Account

Validates a bank account with Loqate.

```
POST https://connect.mindcloud.co/v2/universal/apps/loqate/actions/validate-bank-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loqate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/validate-bank-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountNumber": "string",
    "sortCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loqate/actions/validate-bank-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountNumber": "string",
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
| `accountNumber` | string | yes | The bank account number to validate. |
| `sortCode` | string | yes | The branch sort code for the account number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bank": "string",
      "bankBIC": "string",
      "branch": "string",
      "branchBIC": "string",
      "cHAPSSupported": true,
      "contactAddressLine1": "string",
      "contactAddressLine2": "string",
      "contactFax": "string",
      "contactPhone": "string",
      "contactPostcode": "string",
      "contactPostTown": "string",
      "correctedAccountNumber": "string",
      "correctedSortCode": "string",
      "fasterPaymentsSupported": true,
      "iban": "string",
      "isCorrect": true,
      "isDirectDebitCapable": true,
      "statusInformation": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bank` | string |  |
| `bankBIC` | string |  |
| `branch` | string |  |
| `branchBIC` | string |  |
| `cHAPSSupported` | boolean |  |
| `contactAddressLine1` | string |  |
| `contactAddressLine2` | string |  |
| `contactFax` | string |  |
| `contactPhone` | string |  |
| `contactPostcode` | string |  |
| `contactPostTown` | string |  |
| `correctedAccountNumber` | string |  |
| `correctedSortCode` | string |  |
| `fasterPaymentsSupported` | boolean |  |
| `iban` | string |  |
| `isCorrect` | boolean |  |
| `isDirectDebitCapable` | boolean |  |
| `statusInformation` | string |  |

## Native endpoint

Through the native Loqate API, this operation is `GET /BankAccountValidation/Interactive/Validate/v2.00/json6.ws` (base URL `https://api.addressy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-bank-account.md) for the provider-specific parameters and requirements.

