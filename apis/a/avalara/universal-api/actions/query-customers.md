# Avalara AvaTax: Query Customers



```
POST https://connect.mindcloud.co/v2/universal/apps/avalara/actions/query-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avalara AvaTax `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avalara/actions/query-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avalara/actions/query-customers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": 1
    },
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
| `companyId` | number | yes | Avalara company ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "companyId": 1,
      "country": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "customerCode": "string",
      "id": 1,
      "isBill": true,
      "isShip": true,
      "line1": "string",
      "line2": "string",
      "modifiedDate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "postalCode": "string",
      "region": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `companyId` | number |  |
| `country` | string |  |
| `createdDate` | date |  |
| `customerCode` | string |  |
| `id` | number |  |
| `isBill` | boolean |  |
| `isShip` | boolean |  |
| `line1` | string |  |
| `line2` | string |  |
| `modifiedDate` | date |  |
| `name` | string |  |
| `postalCode` | string |  |
| `region` | string |  |

## Native endpoint

Through the native Avalara AvaTax API, this operation is `GET companies/:companyId/customers` (base URL `{{credentials.environment}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/query-customers.md) for the provider-specific parameters and requirements.

