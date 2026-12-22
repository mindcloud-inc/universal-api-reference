# Firebolt: Update Database

Updates an existing database in Firebolt.

```
POST https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/update-database/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firebolt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/update-database/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "engineHost": "01kjtg5w4vwy72rfew4r8vg135.api.us-east-1.app.firebolt.io",
    "databaseName": "mc_fb_act_20260422_db",
    "alterClause": "SET DESCRIPTION = '\''Updated by MindCloud test'\''"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/update-database/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "engineHost": "01kjtg5w4vwy72rfew4r8vg135.api.us-east-1.app.firebolt.io",
      "databaseName": "mc_fb_act_20260422_db",
      "alterClause": "SET DESCRIPTION = 'Updated by MindCloud test'"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `engineHost` | string | yes | System engine host to execute the ALTER DATABASE statement against. Example: `01kjtg5w4vwy72rfew4r8vg135.api.us-east-1.app.firebolt.io`. |
| `databaseName` | string | yes | The Firebolt database to alter. Example: `mc_fb_act_20260422_db`. |
| `alterClause` | string | yes | The ALTER DATABASE clause, for example SET DESCRIPTION = 'Updated description' or RENAME TO new_database_name. Example: `SET DESCRIPTION = 'Updated by MindCloud test'`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "meta": [
        {}
      ],
      "query": {},
      "rows": 1,
      "statistics": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Returned data rows. |
| `meta` | array<object> | Column metadata for the response. |
| `query` | object | Firebolt query metadata. |
| `rows` | number | Number of rows returned in the data payload. |
| `statistics` | object | Firebolt execution statistics. |

## Native endpoint

Through the native Firebolt API, this operation is `POST https://:engineHost` (base URL `https://api.app.firebolt.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-database.md) for the provider-specific parameters and requirements.

