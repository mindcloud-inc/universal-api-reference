# Firebolt: Firebolt Query Helper

Retrieves query results from Firebolt.

```
POST https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/firebolt-query-helper/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firebolt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/firebolt-query-helper/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "engineHost": "string",
    "engineName": "Ava Chen",
    "database": "string",
    "sqlQuery": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/firebolt-query-helper/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "engineHost": "string",
      "engineName": "Ava Chen",
      "database": "string",
      "sqlQuery": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `engineHost` | string | yes | Firebolt engine host without protocol. |
| `engineName` | string | yes | User engine name for the user-engine URL. |
| `database` | string | yes | Firebolt database name for the user-engine URL. |
| `sqlQuery` | string | yes | Raw SQL statement to execute. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Firebolt API returns.

## Native endpoint

Through the native Firebolt API, this operation is `POST https://:engineHost?engine=:engineName&database=:database&output_format=JSON_Compact` (base URL `https://api.app.firebolt.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/firebolt-query-helper.md) for the provider-specific parameters and requirements.

