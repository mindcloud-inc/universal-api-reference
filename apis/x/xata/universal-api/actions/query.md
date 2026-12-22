# Xata: Execute SQL query



```
POST https://connect.mindcloud.co/v2/universal/apps/xata/actions/query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xata/actions/query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xata/actions/query/run', {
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
| `query` | string | no | SQL query to execute (single query mode). |
| `params[]` | array | no | Positional parameters for the query (`$1`, `$2`, ...). |
| `queries[]` | array | no | Array of queries for batch execution within a single transaction. |
| `arrayMode` | boolean | no | Override array mode for this query (single query mode only). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "command": "string",
      "fields": [
        {}
      ],
      "results": [
        {}
      ],
      "rowAsArray": true,
      "rowCount": 1,
      "rows": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `command` | string | PostgreSQL command tag (e.g. `SELECT`, `INSERT`, `UPDATE`, `DELETE`). |
| `fields` | array<object> | Column metadata for the result set. |
| `results` | array<object> | Results for each query in the batch, in order. |
| `rowAsArray` | boolean | Whether rows are returned as arrays (`true`) or objects (`false`). |
| `rowCount` | number | Number of rows affected by the command. |
| `rows` | array<string> | Result rows. Each row is an object (column-name keys) or an array (when array mode is enabled). |

## Native endpoint

Through the native Xata API, this operation is `POST /sql` (base URL `https://api.xata.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query.md) for the provider-specific parameters and requirements.

