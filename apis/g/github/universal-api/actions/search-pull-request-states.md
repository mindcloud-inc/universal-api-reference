# GitHub: Search Pull Request States



```
POST https://connect.mindcloud.co/v2/universal/apps/github/actions/search-pull-request-states/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/github/actions/search-pull-request-states/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchQuery": "is:pr is:open author:@me archived:false"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/github/actions/search-pull-request-states/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchQuery": "is:pr is:open author:@me archived:false"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchQuery` | string | yes | GitHub search qualifiers, for example: is:pr is:open author:@me archived:false Example: `is:pr is:open author:@me archived:false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GitHub API returns.

## Native endpoint

Through the native GitHub API, this operation is `POST /graphql` (base URL `https://api.github.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-pull-request-states.md) for the provider-specific parameters and requirements.

