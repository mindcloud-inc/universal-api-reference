# Instant: Query Records With Rule Params

Retrieves records from Instant with rule parameters.

```
POST https://connect.mindcloud.co/v2/universal/apps/instant/actions/query-records-with-rule-params/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instant `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instant/actions/query-records-with-rule-params/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instant/actions/query-records-with-rule-params/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | object | yes | InstaQL query object to run. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ruleParams` | object | no | Optional rule parameters for permission-aware queries. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Instant API returns.

## Native endpoint

Through the native Instant API, this operation is `POST /admin/query` (base URL `https://api.instantdb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-records-with-rule-params.md) for the provider-specific parameters and requirements.

