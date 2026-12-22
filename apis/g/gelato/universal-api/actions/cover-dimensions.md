# Gelato: Cover Dimensions

Retrieves cover dimensions for a Gelato product.

```
POST https://connect.mindcloud.co/v2/universal/apps/gelato/actions/cover-dimensions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gelato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gelato/actions/cover-dimensions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productUid": "string",
    "pageCount": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gelato/actions/cover-dimensions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productUid": "string",
      "pageCount": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productUid` | string | yes |  |
| `pageCount` | number | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Gelato API returns.

## Native endpoint

Through the native Gelato API, this operation is `GET https://product.gelatoapis.com/v3/products/{{productUid}}/cover-dimensions` (base URL `https://order.gelatoapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cover-dimensions.md) for the provider-specific parameters and requirements.

