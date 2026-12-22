# SingleStore: List Available Tables with Selection Status

Retrieves available source tables and their ingestion selection status from SingleStore.

```
POST https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/list-available-tables-with-selection-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SingleStore `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/list-available-tables-with-selection-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "database": "string",
    "schema": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/singleStore/actions/list-available-tables-with-selection-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "database": "string",
      "schema": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `database` | string | yes | Database name in the source system. |
| `schema` | string | yes | Schema name inside the selected database. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "selected": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Table identifier returned by the API. |
| `name` | string | Table name. |
| `selected` | boolean | Whether the table is currently selected for ingestion. |

## Native endpoint

Through the native SingleStore API, this operation is `GET /list-db/{database}/{schema}` (base URL `https://{{credentials.flowEndpoint}}:30081/ingest/api/ingest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-tables-with-selection-status.md) for the provider-specific parameters and requirements.

