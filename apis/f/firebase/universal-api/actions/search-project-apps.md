# Firebase: Search Project Apps

Finds apps in a Firebase project.

```
POST https://connect.mindcloud.co/v2/universal/apps/firebase/actions/search-project-apps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firebase `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebase/actions/search-project-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firebase/actions/search-project-apps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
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
| `projectId` | string | yes | Firebase project ID. |
| `filter` | string | no | Firebase app search filter. |
| `showDeleted` | boolean | no | Whether deleted apps should be included in results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiKeyId": "string",
      "appId": "string",
      "displayName": "Ava Chen",
      "expireTime": "string",
      "name": "Ava Chen",
      "namespace": "Ava Chen",
      "platform": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiKeyId` | string | Associated API key ID. |
| `appId` | string | Firebase App ID. |
| `displayName` | string | User-assigned display name. |
| `expireTime` | string | Time the app expires, when applicable. |
| `name` | string | Firebase App resource name. |
| `namespace` | string | Platform-specific app namespace. |
| `platform` | string | Firebase App platform. |
| `state` | string | Lifecycle state of the Firebase App. |

## Native endpoint

Through the native Firebase API, this operation is `GET /v1beta1/projects/[:projectId]:searchApps` (base URL `https://firebase.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-project-apps.md) for the provider-specific parameters and requirements.

