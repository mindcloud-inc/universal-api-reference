# Kite Suite: Get Whiteboard Public URL



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-whiteboard-public-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-whiteboard-public-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-whiteboard-public-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | ID of the whiteboard. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "projectKey": "string",
      "url": "https://example.com",
      "workspaceKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `projectKey` | string | Key of the project. |
| `url` | string | URL of the whiteboard. |
| `workspaceKey` | string | Key of the workspace. |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/white-board/public/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-whiteboard-public-url.md) for the provider-specific parameters and requirements.

