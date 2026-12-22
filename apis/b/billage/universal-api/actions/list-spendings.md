# Billage: List Spendings

Retrieves spending records from Billage by code or date.

```
POST https://connect.mindcloud.co/v2/universal/apps/billage/actions/list-spendings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billage `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billage/actions/list-spendings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billage/actions/list-spendings/run', {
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
| `q` | string | no | Search spendings |
| `ref` | string | no | Reference code |
| `serie` | string | no | Serie |
| `account` | string | no | Account |
| `colour` | string | no | Colour name |
| `dateFrom` | date | no | Date from (yyyy-MM-dd) |
| `dateTo` | date | no | Date to (yyyy-MM-dd) |
| `owner` | string | no | Spending owner |
| `state` | string | no | Spending state |
| `category` | string | no | Spending category |
| `tags[]` | array<string> | no | Spending tags |
| `summarized` | boolean | no | Summarized |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Billage API returns.

## Native endpoint

Through the native Billage API, this operation is `GET /v2/spendings` (base URL `https://app.getbillage.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-spendings.md) for the provider-specific parameters and requirements.

