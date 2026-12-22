# Finmo: Get Virtual Account

Finds a virtual account in Finmo by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/finmo/actions/get-virtual-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finmo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finmo/actions/get-virtual-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "virtualAccountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finmo/actions/get-virtual-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "virtualAccountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `virtualAccountId` | string | yes | Virtual account identifier to retrieve. |
| `includeDeleted` | boolean | no | Include deleted virtual accounts in the lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "createdAt": "string",
      "creditWalletId": "string",
      "currency": "string",
      "customerId": "string",
      "deletedAt": "string",
      "description": "string",
      "expireAt": "string",
      "expiredAt": "string",
      "feesCurrency": "string",
      "feesIncludingTax": 1,
      "feesWithoutTax": 1,
      "isActive": true,
      "isCancellable": true,
      "isChargeable": true,
      "isDeleted": true,
      "isExpired": true,
      "isFeesCharged": true,
      "isRefundable": true,
      "isSenderValidationEnabled": true,
      "metadata": {},
      "organizationReferenceId": "string",
      "orgId": "string",
      "payCode": {},
      "payinMethodName": "Ava Chen",
      "payinMethodParam": {},
      "scope": "string",
      "taxOnFees": 1,
      "transactionId": "string",
      "updatedAt": "string",
      "virtualAccountId": "string",
      "webhookUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `createdAt` | string |  |
| `creditWalletId` | string |  |
| `currency` | string |  |
| `customerId` | string |  |
| `deletedAt` | string |  |
| `description` | string |  |
| `expireAt` | string |  |
| `expiredAt` | string |  |
| `feesCurrency` | string |  |
| `feesIncludingTax` | number |  |
| `feesWithoutTax` | number |  |
| `isActive` | boolean |  |
| `isCancellable` | boolean |  |
| `isChargeable` | boolean |  |
| `isDeleted` | boolean |  |
| `isExpired` | boolean |  |
| `isFeesCharged` | boolean |  |
| `isRefundable` | boolean |  |
| `isSenderValidationEnabled` | boolean |  |
| `metadata` | object |  |
| `organizationReferenceId` | string |  |
| `orgId` | string |  |
| `payCode` | object |  |
| `payinMethodName` | string |  |
| `payinMethodParam` | object |  |
| `scope` | string |  |
| `taxOnFees` | number |  |
| `transactionId` | string |  |
| `updatedAt` | string |  |
| `virtualAccountId` | string |  |
| `webhookUrl` | string |  |

## Native endpoint

Through the native Finmo API, this operation is `GET /virtual-account/:virtual_account_id` (base URL `https://api.finmo.net/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-virtual-account.md) for the provider-specific parameters and requirements.

