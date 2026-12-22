# Donorbox: List Donations

Retrieves donations from Donorbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/donorbox/actions/list-donations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Donorbox `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/donorbox/actions/list-donations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/donorbox/actions/list-donations/run', {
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
| `id` | string | no |  |
| `email` | list<string> | no |  |
| `dateFrom` | string | no |  |
| `dateTo` | string | no |  |
| `campaignId` | list<string> | no |  |
| `campaignName` | string | no |  |
| `donorId` | string | no |  |
| `firstName` | string | no |  |
| `lastName` | string | no |  |
| `amountUsdMin` | string | no | Minimum USD amount filter. |
| `amountUsdMax` | string | no | Maximum USD amount filter. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Donorbox API returns.

## Native endpoint

Through the native Donorbox API, this operation is `GET /donations` (base URL `https://donorbox.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-donations.md) for the provider-specific parameters and requirements.

