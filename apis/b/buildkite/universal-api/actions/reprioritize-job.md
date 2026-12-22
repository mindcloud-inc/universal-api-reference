# Buildkite: Reprioritize Job

Reprioritizes an existing job in Buildkite.

```
POST https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/reprioritize-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Buildkite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/reprioritize-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "build": "string",
    "job": "string",
    "organization": "string",
    "pipeline": "string",
    "priority": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/reprioritize-job/run', {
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
      "pipeline": "string",
      "priority": "string"
    }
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
| `priority` | string | yes | The new priority for the job. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "state": "string",
      "type": "string",
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `state` | string |  |
| `type` | string |  |
| `webUrl` | string |  |

## Native endpoint

Through the native Buildkite API, this operation is `PUT /organizations/:organization/pipelines/:pipeline/builds/:build/jobs/:job/reprioritize` (base URL `https://api.buildkite.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reprioritize-job.md) for the provider-specific parameters and requirements.

