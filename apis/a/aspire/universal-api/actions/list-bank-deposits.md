# Aspire: List Bank Deposits



```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-bank-deposits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-bank-deposits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-bank-deposits/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expand` | string | no |  |
| `filter` | string | no |  |
| `orderBy` | string | no |  |
| `select` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountingMessage": {},
      "bankDepositID": 1,
      "branchCode": "string",
      "branchID": 1,
      "branchName": "Ava Chen",
      "createdByUserID": 1,
      "createdByUserName": "Ava Chen",
      "createdDateTime": "string",
      "dateSentToAccounting": "string",
      "depositAmount": 1,
      "depositDate": "string",
      "depositStatus": "string",
      "resetToNewDate": {},
      "resetToNewUserID": {},
      "resetToNewUserName": {},
      "sentToAccountingUserID": 1,
      "sentToAccountingUserName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountingMessage` | object |  |
| `bankDepositID` | number |  |
| `branchCode` | string |  |
| `branchID` | number |  |
| `branchName` | string |  |
| `createdByUserID` | number |  |
| `createdByUserName` | string |  |
| `createdDateTime` | string |  |
| `dateSentToAccounting` | string |  |
| `depositAmount` | number |  |
| `depositDate` | string |  |
| `depositStatus` | string |  |
| `resetToNewDate` | object |  |
| `resetToNewUserID` | object |  |
| `resetToNewUserName` | object |  |
| `sentToAccountingUserID` | number |  |
| `sentToAccountingUserName` | string |  |

## Native endpoint

Through the native Aspire API, this operation is `GET BankDeposits` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-bank-deposits.md) for the provider-specific parameters and requirements.

