# LaunchDarkly: List Feature Flags

Retrieves feature flags from LaunchDarkly.

```
POST https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/list-feature-flags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaunchDarkly `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/list-feature-flags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectKey": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/list-feature-flags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `projectKey` | string | yes | The LaunchDarkly project key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "clientSideAvailability": {},
      "creationDate": 1,
      "customProperties": {},
      "defaults": {},
      "deprecated": true,
      "description": "string",
      "environments": {},
      "experiments": {},
      "goalIds": [
        "string"
      ],
      "includeInSnippet": true,
      "key": "string",
      "kind": "string",
      "links": {},
      "name": "Ava Chen",
      "tags": [
        "string"
      ],
      "temporary": true,
      "variations": [
        {}
      ],
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `clientSideAvailability` | object |  |
| `creationDate` | number |  |
| `customProperties` | object |  |
| `defaults` | object |  |
| `deprecated` | boolean |  |
| `description` | string |  |
| `environments` | object |  |
| `experiments` | object |  |
| `goalIds` | array<string> |  |
| `includeInSnippet` | boolean |  |
| `key` | string |  |
| `kind` | string |  |
| `links` | object |  |
| `name` | string |  |
| `tags` | array<string> |  |
| `temporary` | boolean |  |
| `variations` | array<object> |  |
| `version` | number |  |

## Native endpoint

Through the native LaunchDarkly API, this operation is `GET /flags/:projectKey` (base URL `https://app.launchdarkly.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-feature-flags.md) for the provider-specific parameters and requirements.

