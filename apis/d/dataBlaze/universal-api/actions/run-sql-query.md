# Data Blaze: Run SQL Query

Runs a SQL query in Data Blaze.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataBlaze/actions/run-sql-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Data Blaze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBlaze/actions/run-sql-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "SELECT Name, Count FROM Mindcloud"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataBlaze/actions/run-sql-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "SELECT Name, Count FROM Mindcloud"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | BSQL query to run inside the Data Blaze space. Example: `SELECT Name, Count FROM Mindcloud`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | array<object> | Rows returned by the BSQL query. |
| `status` | string | Query execution status from Data Blaze. |

## Native endpoint

Through the native Data Blaze API, this operation is `POST /api/database/1OzRoKyYgXpIR32FUO1JMm/query/` (base URL `https://data-api.blaze.today`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-sql-query.md) for the provider-specific parameters and requirements.

