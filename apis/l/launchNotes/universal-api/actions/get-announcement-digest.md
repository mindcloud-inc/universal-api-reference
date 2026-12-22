# LaunchNotes: Get Announcement Digest



```
POST https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/get-announcement-digest/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaunchNotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/get-announcement-digest/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/get-announcement-digest/run', {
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
| `id` | string | yes | Announcement digest identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentType": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deactivatedAt": "2026-05-07T12:00:00.000Z",
      "emailClickedThroughCount": 1,
      "emailOpenedCount": 1,
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string | Digest content type. |
| `createdAt` | date | Digest creation timestamp. |
| `deactivatedAt` | date | Digest deactivation timestamp. |
| `emailClickedThroughCount` | number | Digest email click-through count. |
| `emailOpenedCount` | number | Digest email open count. |
| `id` | string | Announcement digest identifier. |

## Native endpoint

Through the native LaunchNotes API, this operation is `POST /graphql` (base URL `https://app.launchnotes.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-announcement-digest.md) for the provider-specific parameters and requirements.

