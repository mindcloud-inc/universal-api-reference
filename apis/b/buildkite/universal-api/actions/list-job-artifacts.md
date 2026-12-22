# Buildkite: List Job Artifacts

Retrieves job artifacts from Buildkite.

```
POST https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/list-job-artifacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Buildkite `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/list-job-artifacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "build": "string",
    "job": "string",
    "organization": "string",
    "pipeline": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/list-job-artifacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "build": "string",
      "job": "string",
      "organization": "string",
      "pipeline": "string"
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
| `build` | string | yes | The Buildkite build number or UUID, depending on the endpoint. |
| `job` | string | yes | The Buildkite job UUID. |
| `organization` | string | yes | The Buildkite organization slug. |
| `pipeline` | string | yes | The Buildkite pipeline slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "downloadUrl": "https://example.com",
      "fileSize": 1,
      "id": "string",
      "path": "string",
      "sha1sum": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `downloadUrl` | string |  |
| `fileSize` | number |  |
| `id` | string |  |
| `path` | string |  |
| `sha1sum` | string |  |

## Native endpoint

Through the native Buildkite API, this operation is `GET /organizations/:organization/pipelines/:pipeline/builds/:build/jobs/:job/artifacts` (base URL `https://api.buildkite.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-job-artifacts.md) for the provider-specific parameters and requirements.

