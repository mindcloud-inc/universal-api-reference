# Firebolt: Vacuum Table

Updates table storage in Firebolt with VACUUM.

```
POST https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/vacuum-table/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firebolt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/vacuum-table/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "engineHost": "account-1-mindcloud.api.us-east-1.app.firebolt.io",
    "tableName": "mc_fb_act_20260422_table"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/vacuum-table/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "engineHost": "account-1-mindcloud.api.us-east-1.app.firebolt.io",
      "tableName": "mc_fb_act_20260422_table"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `engineHost` | string | yes | User engine host to execute the VACUUM statement against. Example: `account-1-mindcloud.api.us-east-1.app.firebolt.io`. |
| `tableName` | string | yes | The Firebolt table or aggregating index to vacuum. Example: `mc_fb_act_20260422_table`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `engineName` | string | no | Optional engine name to send as the Firebolt engine query parameter. Example: `mc_fb_act_20260422_engine`. |
| `database` | string | no | Optional Firebolt database to execute the VACUUM statement in. Example: `mc_fb_act_20260422_db`. |
| `vacuumOptions` | string | no | Optional VACUUM options, for example INDEXES = NONE or MAX_CONCURRENCY = 1. Example: `INDEXES = NONE`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "monitorSql": "string",
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Firebolt async acceptance message. |
| `monitorSql` | string | SQL statement that can be used to check the async query status. |
| `token` | string | Firebolt async query token. |

## Native endpoint

Through the native Firebolt API, this operation is `POST https://:engineHost` (base URL `https://api.app.firebolt.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/vacuum-table.md) for the provider-specific parameters and requirements.

