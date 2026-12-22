# LaunchDarkly: Get Context

Retrieves a context from LaunchDarkly by kind and key.

```
POST https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/get-context/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaunchDarkly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/get-context/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "environmentKey": "string",
    "key": "string",
    "kind": "string",
    "projectKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/get-context/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "environmentKey": "string",
      "key": "string",
      "kind": "string",
      "projectKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `environmentKey` | string | yes | The LaunchDarkly environment key. |
| `key` | string | yes | The LaunchDarkly context key. |
| `kind` | string | yes | The LaunchDarkly context kind. |
| `projectKey` | string | yes | The LaunchDarkly project key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_environmentId": "string",
      "_links": {},
      "continuationToken": "string",
      "items": [
        {}
      ],
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_environmentId` | string | The environment ID where the context was evaluated. |
| `_links` | object | Pagination and related resource links for the context lookup response. |
| `continuationToken` | string | Pagination token for fetching the next page of contexts. |
| `items` | array<object> | The collection of context records returned by the lookup. |
| `totalCount` | number | The number of contexts returned for the lookup. |

## Native endpoint

Through the native LaunchDarkly API, this operation is `GET /projects/:projectKey/environments/:environmentKey/contexts/:kind/:key` (base URL `https://app.launchdarkly.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-context.md) for the provider-specific parameters and requirements.

