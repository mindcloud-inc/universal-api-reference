# Loqate: Batch Validate Bank Accounts

Validates multiple bank accounts with Loqate.

```
POST https://connect.mindcloud.co/v2/universal/apps/loqate/actions/batch-validate-bank-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loqate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/batch-validate-bank-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountNumbers": "string",
    "sortCodes": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loqate/actions/batch-validate-bank-accounts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountNumbers": "string",
      "sortCodes": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountNumbers` | string | yes | Comma-separated bank account numbers to validate. |
| `sortCodes` | string | yes | Comma-separated branch sort codes for the account numbers. |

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
      "contactAddressLine1": "string",
      "contactAddressLine2": "string",
      "contactFax": "string",
      "contactPhone": "string",
      "contactPostcode": "string",
      "contactPostTown": "string",
      "correctedAccountNumber": "string",
      "correctedSortCode": "string",
      "iban": "string",
      "isCorrect": true,
      "isDirectDebitCapable": true,
      "originalAccountNumber": "string",
      "originalSortCode": "string",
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
| `contactAddressLine1` | string |  |
| `contactAddressLine2` | string |  |
| `contactFax` | string |  |
| `contactPhone` | string |  |
| `contactPostcode` | string |  |
| `contactPostTown` | string |  |
| `correctedAccountNumber` | string |  |
| `correctedSortCode` | string |  |
| `iban` | string |  |
| `isCorrect` | boolean |  |
| `isDirectDebitCapable` | boolean |  |
| `originalAccountNumber` | string |  |
| `originalSortCode` | string |  |
| `statusInformation` | string |  |

## Native endpoint

Through the native Loqate API, this operation is `GET /BankAccountValidation/Batch/Validate/v1.00/json6.ws` (base URL `https://api.addressy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-validate-bank-accounts.md) for the provider-specific parameters and requirements.

