# Firebase: List Firebase Projects

Retrieves Firebase projects.

```
POST https://connect.mindcloud.co/v2/universal/apps/firebase/actions/list-firebase-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firebase `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebase/actions/list-firebase-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firebase/actions/list-firebase-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "annotations": {},
      "displayName": "Ava Chen",
      "etag": "string",
      "name": "Ava Chen",
      "projectId": "string",
      "projectNumber": "string",
      "resources": {},
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annotations` | object | User-defined project annotations. |
| `displayName` | string | User-assigned display name. |
| `etag` | string | Server-computed concurrency token. |
| `name` | string | Firebase Project resource name. |
| `projectId` | string | User-assigned unique project ID. |
| `projectNumber` | string | Google-assigned project number. |
| `resources` | object | Associated Google Cloud resources. |
| `state` | string | Lifecycle state of the Firebase Project. |

## Native endpoint

Through the native Firebase API, this operation is `GET /v1beta1/projects` (base URL `https://firebase.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-firebase-projects.md) for the provider-specific parameters and requirements.

