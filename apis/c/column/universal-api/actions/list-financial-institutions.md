# Column: List Financial Institutions



```
POST https://connect.mindcloud.co/v2/universal/apps/column/actions/list-financial-institutions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Column `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/column/actions/list-financial-institutions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/column/actions/list-financial-institutions/run', {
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
| `countryCode` | string | no | ISO 3166-1 Alpha-2 country code for institution filtering. |
| `name` | string | no | Case-insensitive keywords in institution full names. |
| `routingNumberType` | string | no | Routing number type filter: aba or bic. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "achEligible": true,
      "checkEligible": true,
      "city": "string",
      "countryCode": "string",
      "createdAt": "string",
      "fullName": "Ava Chen",
      "phoneNumber": "string",
      "realtimeEligible": true,
      "realtimeRfpEligible": true,
      "routingNumber": "string",
      "routingNumberType": "string",
      "shortName": "Ava Chen",
      "state": "string",
      "streetAddress": "string",
      "updatedAt": "string",
      "wireEligible": true,
      "wireSettlementOnly": true,
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `achEligible` | boolean |  |
| `checkEligible` | boolean |  |
| `city` | string |  |
| `countryCode` | string |  |
| `createdAt` | string |  |
| `fullName` | string |  |
| `phoneNumber` | string |  |
| `realtimeEligible` | boolean |  |
| `realtimeRfpEligible` | boolean |  |
| `routingNumber` | string |  |
| `routingNumberType` | string |  |
| `shortName` | string |  |
| `state` | string |  |
| `streetAddress` | string |  |
| `updatedAt` | string |  |
| `wireEligible` | boolean |  |
| `wireSettlementOnly` | boolean |  |
| `zipCode` | string |  |

## Native endpoint

Through the native Column API, this operation is `GET /institutions` (base URL `https://api.column.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-financial-institutions.md) for the provider-specific parameters and requirements.

