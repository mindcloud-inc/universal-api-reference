# HirePOS: List Sales Stock Levels

Retrieves sales stock levels from HirePOS as a CSV feed.

```
POST https://connect.mindcloud.co/v2/universal/apps/hirePOS/actions/list-sales-stock-levels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HirePOS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hirePOS/actions/list-sales-stock-levels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "code": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hirePOS/actions/list-sales-stock-levels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "code": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | yes | HirePOS subscription code for the sales stock feed. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recalc` | string | no | Set True to recalculate quantity in stock in real time. This may impact performance. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native HirePOS API returns.

## Native endpoint

Through the native HirePOS API, this operation is `GET /API/SalesStockLevels` (base URL `https://api.hirepos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sales-stock-levels.md) for the provider-specific parameters and requirements.

