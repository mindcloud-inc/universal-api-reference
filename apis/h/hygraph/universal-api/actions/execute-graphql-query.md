# Hygraph: Execute GraphQL Query

Executes a GraphQL query in Hygraph.

```
POST https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/execute-graphql-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hygraph `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/execute-graphql-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query { assets(first: 10) { id fileName url } }"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/execute-graphql-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query { assets(first: 10) { id fileName url } }"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL query document to execute against the configured Hygraph Content API endpoint. Example: `query { assets(first: 10) { id fileName url } }`. |
| `variables` | object | no | Optional GraphQL variables object for the query. Example: `[object Object]`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Hygraph API returns.

## Native endpoint

Through the native Hygraph API, this operation is `POST` (base URL `{{credentials.endpoint}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/execute-graphql-query.md) for the provider-specific parameters and requirements.

