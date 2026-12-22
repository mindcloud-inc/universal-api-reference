# Fivetran: Get Source Table Columns Config

Retrieves source table column configuration from Fivetran.

```
POST https://connect.mindcloud.co/v2/universal/apps/fivetran/actions/get-source-table-columns-config/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fivetran `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fivetran/actions/get-source-table-columns-config/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connectionId": "string",
    "schema": "string",
    "table": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fivetran/actions/get-source-table-columns-config/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connectionId": "string",
      "schema": "string",
      "table": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionId` | string | yes | The unique identifier for the connection within Fivetran. |
| `schema` | string | yes | The database schema name within the destination. |
| `table` | string | yes | The source table name from the connection schema. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "enabled": true,
      "hashed": true,
      "isPrimaryKey": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `enabled` | boolean |  |
| `hashed` | boolean |  |
| `isPrimaryKey` | boolean |  |
| `name` | string |  |

## Native endpoint

Through the native Fivetran API, this operation is `GET /connections/[:connectionId]/schemas/[:schema]/tables/[:table]/columns` (base URL `https://api.fivetran.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-source-table-columns-config.md) for the provider-specific parameters and requirements.

