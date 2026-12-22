# remberg: Get Work Order Stock Changes By External Reference

Retrieves stock changes for a remberg work order by external reference.

```
POST https://connect.mindcloud.co/v2/universal/apps/remberg/actions/get-work-order-stock-changes-by-external-reference/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a remberg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remberg/actions/get-work-order-stock-changes-by-external-reference/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/remberg/actions/get-work-order-stock-changes-by-external-reference/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native remberg API returns.

## Native endpoint

Through the native remberg API, this operation is `GET /v2/work-orders/erp/{externalReference}/stock-changes` (base URL `https://api.remberg.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-work-order-stock-changes-by-external-reference.md) for the provider-specific parameters and requirements.

