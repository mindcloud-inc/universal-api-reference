# Universe: Get Viewer

Retrieves the authenticated viewer from Universe.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-viewer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-viewer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query { viewer { id firstName lastName memberships { nodes { id owner { id name } } } } }"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-viewer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query { viewer { id firstName lastName memberships { nodes { id owner { id name } } } } }"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Default read-only viewer query used to validate the authenticated Universe connection and inspect memberships. Default: `query GetViewer {\n  viewer {\n    id\n    firstName\n    lastName\n    email\n    host\n    memberships {\n      nodes {\n        id\n        organizationName\n        owner {\n          id\n          name\n          slug\n        }\n      }\n    }\n  }\n}`. Example: `query { viewer { id firstName lastName memberships { nodes { id owner { id name } } } } }`. |
| `variables` | object | no | Optional GraphQL variables as a JSON object string for the default viewer query. Default: `{}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-viewer.md) for the provider-specific parameters and requirements.

