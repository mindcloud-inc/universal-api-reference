# Firebolt: Describe Object

Retrieves object details from Firebolt.

```
POST https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/describe-object/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firebolt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/describe-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "engineUrl": "account-1-mindcloud.api.us-east-1.app.firebolt.io",
    "engineName": "mc_fb_act_20260422_engine",
    "database": "mc_fb_act_20260422_db",
    "tableName": "mc_stage3_20260422_table1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/describe-object/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "engineUrl": "account-1-mindcloud.api.us-east-1.app.firebolt.io",
      "engineName": "mc_fb_act_20260422_engine",
      "database": "mc_fb_act_20260422_db",
      "tableName": "mc_stage3_20260422_table1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `engineUrl` | string | yes | Firebolt user engine host, for example account-1-mindcloud.api.us-east-1.app.firebolt.io. Example: `account-1-mindcloud.api.us-east-1.app.firebolt.io`. |
| `engineName` | string | yes | Name of the user engine, for example mc_fb_act_20260422_engine. Example: `mc_fb_act_20260422_engine`. |
| `database` | string | yes | Database to use for the statement. Example: `mc_fb_act_20260422_db`. |
| `tableName` | string | yes | Table name to describe. Firebolt's DESCRIBE reference is table-scoped. Example: `mc_stage3_20260422_table1`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Firebolt API returns.

## Native endpoint

Through the native Firebolt API, this operation is `POST https://:engineUrl` (base URL `https://api.app.firebolt.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/describe-object.md) for the provider-specific parameters and requirements.

