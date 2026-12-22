# Walla Form: Get Project



```
POST https://connect.mindcloud.co/v2/universal/apps/wallaForm/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walla Form `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wallaForm/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceKey": "string",
    "projectKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wallaForm/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceKey": "string",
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
| `workspaceKey` | string | yes | The Walla workspace key. |
| `projectKey` | string | yes | The Walla project key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": true,
      "bgColor": "string",
      "brandLogoUrl": "https://example.com",
      "closeDateTime": "2026-05-07T12:00:00.000Z",
      "displayTitle": "string",
      "emoji": "string",
      "enableCloseScheduling": true,
      "enableOpenScheduling": true,
      "enableResponseLimit": true,
      "hiddenFields": [
        {}
      ],
      "isDeployed": true,
      "key": "string",
      "metadata": {},
      "openDateTime": "2026-05-07T12:00:00.000Z",
      "responseLimit": 1,
      "responseNumber": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | boolean |  |
| `bgColor` | string |  |
| `brandLogoUrl` | string |  |
| `closeDateTime` | date |  |
| `displayTitle` | string |  |
| `emoji` | string |  |
| `enableCloseScheduling` | boolean |  |
| `enableOpenScheduling` | boolean |  |
| `enableResponseLimit` | boolean |  |
| `hiddenFields` | array<object> |  |
| `isDeployed` | boolean |  |
| `key` | string |  |
| `metadata` | object |  |
| `openDateTime` | date |  |
| `responseLimit` | number |  |
| `responseNumber` | number |  |
| `title` | string |  |

## Native endpoint

Through the native Walla Form API, this operation is `GET /workspace/:workspaceKey/project/:projectKey` (base URL `https://walla-api.data-lab.workers.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

