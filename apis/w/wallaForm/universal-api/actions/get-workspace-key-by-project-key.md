# Walla Form: Get Workspace Key by Project Key



```
POST https://connect.mindcloud.co/v2/universal/apps/wallaForm/actions/get-workspace-key-by-project-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walla Form `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wallaForm/actions/get-workspace-key-by-project-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wallaForm/actions/get-workspace-key-by-project-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `projectKey` | string | yes | The Walla project key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "workspaceKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `workspaceKey` | string |  |

## Native endpoint

Through the native Walla Form API, this operation is `GET /workspace/query/projectKey` (base URL `https://walla-api.data-lab.workers.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace-key-by-project-key.md) for the provider-specific parameters and requirements.

