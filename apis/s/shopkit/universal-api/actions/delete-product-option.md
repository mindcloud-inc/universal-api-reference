# Shopkit: Delete Product Option

Deletes an existing product option from Shopkit.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/delete-product-option/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopkit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/delete-product-option/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/delete-product-option/run', {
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



## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Shopkit API returns.

## Native endpoint

Through the native Shopkit API, this operation is `DELETE /product/:id/option/:id_option` (base URL `https://api.shopk.it/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-product-option.md) for the provider-specific parameters and requirements.

