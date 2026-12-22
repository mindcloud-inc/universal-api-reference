# Action1: Search

Finds Action1 objects in an organization by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/action1/actions/search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Action1 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string",
    "query": "server patch"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/action1/actions/search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string",
      "query": "server patch"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | string | yes | Provide an organization ID. Most API calls are scoped to one organization. |
| `query` | string | yes | Provide a query for searching. Example: `server patch`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alertable": "string",
      "builtin": "string",
      "children": "string",
      "dataSources": [
        {}
      ],
      "description": "string",
      "id": "string",
      "largeImage": "string",
      "longDescription": "string",
      "name": "Ava Chen",
      "parentCategory": "string",
      "reportData": "string",
      "reportErrors": "string",
      "self": "string",
      "simple": "string",
      "smallImage": "string",
      "summaryCustomizable": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alertable` | string |  |
| `builtin` | string |  |
| `children` | string |  |
| `dataSources` | array<object> |  |
| `description` | string |  |
| `id` | string |  |
| `largeImage` | string |  |
| `longDescription` | string |  |
| `name` | string |  |
| `parentCategory` | string |  |
| `reportData` | string |  |
| `reportErrors` | string |  |
| `self` | string |  |
| `simple` | string |  |
| `smallImage` | string |  |
| `summaryCustomizable` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Action1 API, this operation is `GET /search/:orgId` (base URL `https://app.action1.com/api/3.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search.md) for the provider-specific parameters and requirements.

