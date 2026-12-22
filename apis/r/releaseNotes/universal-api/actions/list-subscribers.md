# ReleaseNotes: List Subscribers

Retrieves subscribers from ReleaseNotes.

```
POST https://connect.mindcloud.co/v2/universal/apps/releaseNotes/actions/list-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ReleaseNotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/releaseNotes/actions/list-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "11233"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/releaseNotes/actions/list-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "11233"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The numeric Project ID shown in ReleaseNotes URLs like /manage/project/1234/releases/4321. Example: `11233`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedVia": "string",
      "createdAt": "string",
      "id": 1,
      "medium": "string",
      "name": "Ava Chen",
      "teamId": 1,
      "uid": "string",
      "unsubscribedAt": "string",
      "updatedAt": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedVia` | string |  |
| `createdAt` | string |  |
| `id` | number |  |
| `medium` | string |  |
| `name` | string |  |
| `teamId` | number |  |
| `uid` | string |  |
| `unsubscribedAt` | string |  |
| `updatedAt` | string |  |
| `value` | string |  |

## Native endpoint

Through the native ReleaseNotes API, this operation is `GET /projects/:projectId/subscribers` (base URL `https://api.releasenotes.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscribers.md) for the provider-specific parameters and requirements.

