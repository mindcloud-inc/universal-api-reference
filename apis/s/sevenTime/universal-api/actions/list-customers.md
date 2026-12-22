# Seven Time: List Customers

Retrieves customers from a Seven Time workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven Time `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-customers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-customers/run', {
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
| `name` | string | no |  |
| `customerNumber` | string | no |  |
| `organizationNumber` | string | no |  |
| `city` | string | no |  |
| `lastModified` | date | no | Return customers modified since the provided timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "billingSettings": {},
      "city": "string",
      "customerNumber": "string",
      "documents": [
        {}
      ],
      "email": "ava@example.com",
      "Id": "string",
      "name": "Ava Chen",
      "organizationNumber": "string",
      "phone": "string",
      "vatNumber": "string",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `billingSettings` | object |  |
| `city` | string |  |
| `customerNumber` | string |  |
| `documents` | array<object> |  |
| `email` | string |  |
| `Id` | string |  |
| `name` | string |  |
| `organizationNumber` | string |  |
| `phone` | string |  |
| `vatNumber` | string |  |
| `zipCode` | string |  |

## Native endpoint

Through the native Seven Time API, this operation is `GET /customers` (base URL `https://app.seventime.se/api/2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-customers.md) for the provider-specific parameters and requirements.

