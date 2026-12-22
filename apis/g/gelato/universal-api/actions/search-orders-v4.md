# Gelato: Search Orders v4

Finds orders in Gelato v4 by filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/gelato/actions/search-orders-v4/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gelato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gelato/actions/search-orders-v4/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gelato/actions/search-orders-v4/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids[]` | array<string> | no |  |
| `orderReferenceId` | string | no |  |
| `orderReferenceIds[]` | array<string> | no |  |
| `orderTypes[]` | array<string> | no |  |
| `channels[]` | array<string> | no |  |
| `countries[]` | array<string> | no |  |
| `currencies[]` | array<string> | no |  |
| `financialStatuses[]` | array<string> | no |  |
| `fulfillmentStatuses[]` | array<string> | no |  |
| `search` | string | no |  |
| `startDate` | string | no |  |
| `endDate` | string | no |  |
| `storeIds[]` | array<string> | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Gelato API returns.

## Native endpoint

Through the native Gelato API, this operation is `POST /v4/orders:search` (base URL `https://order.gelatoapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-orders-v4.md) for the provider-specific parameters and requirements.

