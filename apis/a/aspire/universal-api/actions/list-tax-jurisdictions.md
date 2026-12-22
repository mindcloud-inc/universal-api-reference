# Aspire: List Tax Jurisdictions

Retrieve a list of tax jurisdictions.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-tax-jurisdictions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-tax-jurisdictions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-tax-jurisdictions/run', {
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
      "accountNumber": "string",
      "active": true,
      "divisionCode": "string",
      "divisionID": 1,
      "divisionName": "Ava Chen",
      "equipmentExpenseAccountNumber": "string",
      "indirect": true,
      "materialExpenseAccountNumber": "string",
      "otherExpenseAccountNumber": "string",
      "subExpenseAccountNumber": "string",
      "workersCompID": 1,
      "workersCompName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountNumber` | string |  |
| `active` | boolean |  |
| `divisionCode` | string |  |
| `divisionID` | number |  |
| `divisionName` | string |  |
| `equipmentExpenseAccountNumber` | string |  |
| `indirect` | boolean |  |
| `materialExpenseAccountNumber` | string |  |
| `otherExpenseAccountNumber` | string |  |
| `subExpenseAccountNumber` | string |  |
| `workersCompID` | number |  |
| `workersCompName` | string |  |

## Native endpoint

Through the native Aspire API, this operation is `GET TaxJurisdictions` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tax-jurisdictions.md) for the provider-specific parameters and requirements.

