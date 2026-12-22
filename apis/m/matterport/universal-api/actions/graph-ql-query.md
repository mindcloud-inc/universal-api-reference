# Matterport: GraphQL Query

Makes an authenticated GraphQL request to Matterport.

```
POST https://connect.mindcloud.co/v2/universal/apps/matterport/actions/graph-ql-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matterport `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matterport/actions/graph-ql-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query { models { totalResults results { id name } } }"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matterport/actions/graph-ql-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query { models { totalResults results { id name } } }"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL query to send to Matterport. Example: `query { models { totalResults results { id name } } }`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | no | GraphQL variables object for the query. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Matterport API returns.

## Native endpoint

Through the native Matterport API, this operation is `POST api/models/graph` (base URL `https://api.matterport.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/graph-ql-query.md) for the provider-specific parameters and requirements.

