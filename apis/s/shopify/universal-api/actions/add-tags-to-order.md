# Shopify: Add Tags to Order



```
POST https://connect.mindcloud.co/v2/universal/apps/shopify/actions/add-tags-to-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopify/actions/add-tags-to-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.id": "gid://shopify/Order/7151139979451",
    "variables.tags[]": "m.c.s.y.n.c"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopify/actions/add-tags-to-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.id": "gid://shopify/Order/7151139979451",
      "variables.tags[]": "m.c.s.y.n.c"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | no |  |
| `variables.id` | string | yes | Shopify Order GID, for example gid://shopify/Order/7151139979451. Example: `gid://shopify/Order/7151139979451`. |
| `variables.tags[]` | array<string> | yes | One or more tags to add. Existing order tags are preserved. Example: `m.c.s.y.n.c`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Shopify API returns.

## Native endpoint

Through the native Shopify API, this operation is `POST 2026-07/graphql.json` (base URL `https://{{credentials.storeName}}.myshopify.com/admin/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-tags-to-order.md) for the provider-specific parameters and requirements.

