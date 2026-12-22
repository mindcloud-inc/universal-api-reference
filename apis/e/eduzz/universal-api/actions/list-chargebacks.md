# Eduzz: List Chargebacks

Retrieves chargebacks from Eduzz using the provided filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/list-chargebacks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eduzz `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/list-chargebacks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endDate": "2026-03-18",
    "startDate": "2024-01-01"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/list-chargebacks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endDate": "2026-03-18",
      "startDate": "2024-01-01"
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
| `buyerEmail` | string | no | Filter chargebacks by buyer email. |
| `chargebackStatus` | string | no | Filter chargebacks by status. |
| `endDate` | string | yes | Include chargebacks through this date. Example: `2026-03-18`. |
| `id` | string | no | Chargeback id. |
| `startDate` | string | yes | Include chargebacks from this date onward. Example: `2024-01-01`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Eduzz API returns.

## Native endpoint

Through the native Eduzz API, this operation is `GET /myeduzz/v1/sales/chargebacks` (base URL `https://api.eduzz.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-chargebacks.md) for the provider-specific parameters and requirements.

