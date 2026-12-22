# Tricentis qTest: List Linked Artifacts

Retrieves linked artifacts from Tricentis qTest.

```
POST https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-linked-artifacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tricentis qTest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-linked-artifacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-linked-artifacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | ID of the qTest project. |
| `type` | string | yes | Artifact type such as releases, builds, requirements, test-cases, test-runs, test-logs, test-steps, or defects. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "link_type": "https://example.com",
      "objects": [
        {}
      ],
      "pid": "string",
      "self": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `link_type` | string |  |
| `objects` | array<object> |  |
| `pid` | string |  |
| `self` | string |  |

## Native endpoint

Through the native Tricentis qTest API, this operation is `GET /projects/{projectId}/linked-artifacts` (base URL `https://mindcloudapps.qtestnet.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-linked-artifacts.md) for the provider-specific parameters and requirements.

