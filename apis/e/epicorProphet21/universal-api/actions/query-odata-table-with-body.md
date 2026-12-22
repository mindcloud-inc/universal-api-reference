# Epicor Prophet 21: Query OData Table with Body



```
POST https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/query-odata-table-with-body/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Epicor Prophet 21 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/query-odata-table-with-body/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableName": "supplier",
    "queryOptions": "$select=supplier_id,supplier_name&$filter=supplier_id gt 0&$top=25"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/query-odata-table-with-body/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tableName": "supplier",
      "queryOptions": "$select=supplier_id,supplier_name&$filter=supplier_id gt 0&$top=25"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tableName` | list<string> | yes | Example: `supplier`. |
| `queryOptions` | string | yes | Example: `$select=supplier_id,supplier_name&$filter=supplier_id gt 0&$top=25`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Epicor Prophet 21 API returns.

## Native endpoint

Through the native Epicor Prophet 21 API, this operation is `POST /odataservice/odata/table/:tableName/$query` (base URL `{{credentials.apiUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-odata-table-with-body.md) for the provider-specific parameters and requirements.

