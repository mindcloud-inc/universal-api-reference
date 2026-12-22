# Eduzz: List Sales

Retrieves sales from Eduzz using the provided filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/list-sales/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eduzz `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/list-sales/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endDate": "2026-03-18T23:59:59Z",
    "startDate": "2024-01-01T00:00:00Z"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/list-sales/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endDate": "2026-03-18T23:59:59Z",
      "startDate": "2024-01-01T00:00:00Z"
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
| `affiliateId` | string | no | Filter sales by affiliate id. Example: `654321`. |
| `buyerDocument` | string | no | Filter sales by buyer document. Example: `12345678901`. |
| `buyerEmail` | string | no | Filter sales by buyer email. Example: `buyer@example.com`. |
| `contractId` | string | no | Filter sales by contract id. Example: `123456`. |
| `endDate` | string | yes | Include sales through this date. Example: `2026-03-18T23:59:59Z`. |
| `productId` | string | no | Filter sales by product id. Example: `987654`. |
| `referenceDate` | string | no | Sales date basis accepted by Eduzz. Example: `paidAt`. |
| `startDate` | string | yes | Include sales from this date onward. Example: `2024-01-01T00:00:00Z`. |
| `status` | string | no | Filter sales by status. Example: `paid`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Eduzz API returns.

## Native endpoint

Through the native Eduzz API, this operation is `GET /myeduzz/v1/sales` (base URL `https://api.eduzz.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sales.md) for the provider-specific parameters and requirements.

