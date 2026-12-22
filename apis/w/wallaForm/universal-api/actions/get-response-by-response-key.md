# Walla Form: Get Response by Response Key



```
POST https://connect.mindcloud.co/v2/universal/apps/wallaForm/actions/get-response-by-response-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walla Form `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wallaForm/actions/get-response-by-response-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceKey": "string",
    "projectKey": "string",
    "responseKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wallaForm/actions/get-response-by-response-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceKey": "string",
      "projectKey": "string",
      "responseKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceKey` | string | yes | The Walla workspace key. |
| `projectKey` | string | yes | The Walla project key. |
| `responseKey` | string | yes | The response key returned by Walla. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | object |  |

## Native endpoint

Through the native Walla Form API, this operation is `GET /workspace/:workspaceKey/project/:projectKey/response/get/responseKey/:responseKey` (base URL `https://walla-api.data-lab.workers.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-response-by-response-key.md) for the provider-specific parameters and requirements.

