# Anvil: Publish Weld

Publishes an existing weld in Anvil.

```
POST https://connect.mindcloud.co/v2/universal/apps/anvil/actions/publish-weld/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anvil `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anvil/actions/publish-weld/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.eid": "string",
    "variables.title": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anvil/actions/publish-weld/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.eid": "string",
      "variables.title": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.eid` | string | yes | Provide EID for Publish Weld. |
| `variables.title` | string | yes | Provide Title for Publish Weld. |
| `variables.description` | string | no | Provide Description for Publish Weld. |
| `variables.migrateOpenWeldDatas` | boolean | no | Provide Migrate Open Weld Datas for Publish Weld. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Anvil API returns.

## Native endpoint

Through the native Anvil API, this operation is `POST /` (base URL `https://graphql.useanvil.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/publish-weld.md) for the provider-specific parameters and requirements.

