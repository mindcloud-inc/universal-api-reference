# Buildkite: Get Build

Retrieves a build from Buildkite.

```
POST https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/get-build/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Buildkite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/get-build/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "build": "string",
    "organization": "string",
    "pipeline": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/get-build/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "build": "string",
      "organization": "string",
      "pipeline": "string"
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
| `organization` | string | yes | The Buildkite organization slug. |
| `pipeline` | string | yes | The Buildkite pipeline slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "branch": "string",
      "commit": "string",
      "createdAt": "string",
      "id": "string",
      "message": "string",
      "number": 1,
      "state": "string",
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `branch` | string |  |
| `commit` | string |  |
| `createdAt` | string |  |
| `id` | string |  |
| `message` | string |  |
| `number` | number |  |
| `state` | string |  |
| `webUrl` | string |  |

## Native endpoint

Through the native Buildkite API, this operation is `GET /organizations/:organization/pipelines/:pipeline/builds/:build` (base URL `https://api.buildkite.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-build.md) for the provider-specific parameters and requirements.

