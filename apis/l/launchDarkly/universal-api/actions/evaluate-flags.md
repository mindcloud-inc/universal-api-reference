# LaunchDarkly: Evaluate Flags

Evaluates feature flags for a LaunchDarkly context.

```
POST https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/evaluate-flags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaunchDarkly `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/evaluate-flags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "environmentKey": "string",
    "projectKey": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/evaluate-flags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "environmentKey": "string",
      "projectKey": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `environmentKey` | string | yes | The LaunchDarkly environment key. |
| `projectKey` | string | yes | The LaunchDarkly project key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "key": "string",
      "links": {},
      "name": "Ava Chen",
      "reason": {},
      "value": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `key` | string |  |
| `links` | object |  |
| `name` | string |  |
| `reason` | object |  |
| `value` | boolean |  |

## Native endpoint

Through the native LaunchDarkly API, this operation is `POST /projects/:projectKey/environments/:environmentKey/flags/evaluate` (base URL `https://app.launchdarkly.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/evaluate-flags.md) for the provider-specific parameters and requirements.

