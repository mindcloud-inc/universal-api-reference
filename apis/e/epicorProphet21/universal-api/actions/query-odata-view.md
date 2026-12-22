# Epicor Prophet 21: Query OData View



```
POST https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/query-odata-view/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Epicor Prophet 21 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/query-odata-view/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "viewName": "p21_view_supplier"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/query-odata-view/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "viewName": "p21_view_supplier"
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
| `viewName` | string | yes | Example: `p21_view_supplier`. |
| `select` | string | no | Accepts multiple values in one string, delimited by `,`. Example: `supplier_id,supplier_name`. |
| `filter` | string | no | OData filter expression. Quote string values and double embedded single quotes. Combine values with or; do not use in, which can be silently ignored. Example: `supplier_id eq 10050`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `count` | boolean | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Epicor Prophet 21 API returns.

## Native endpoint

Through the native Epicor Prophet 21 API, this operation is `GET /odataservice/odata/view/:viewName` (base URL `{{credentials.apiUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/query-odata-view.md) for the provider-specific parameters and requirements.

