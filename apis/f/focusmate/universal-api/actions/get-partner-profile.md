# Focusmate: Get Partner Profile

Retrieves a user's public Focusmate profile.

```
POST https://connect.mindcloud.co/v2/universal/apps/focusmate/actions/get-partner-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Focusmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/focusmate/actions/get-partner-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "5edcf2e5-539c-4250-966a-468a7ddfa38d"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/focusmate/actions/get-partner-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "5edcf2e5-539c-4250-966a-468a7ddfa38d"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | Focusmate user ID to retrieve public profile data for. Example: `5edcf2e5-539c-4250-966a-468a7ddfa38d`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "user": {
        "isFavorite": true,
        "name": "Ava Chen",
        "photoUrl": "https://example.com",
        "timeZone": "string",
        "totalSessionCount": 1,
        "userId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `user.isFavorite` | boolean | Whether the requested user is currently a favorite partner for the calling user. |
| `user.name` | string | Name of the requested Focusmate user. |
| `user.photoUrl` | string | Profile photo URL when available. |
| `user.timeZone` | string | IANA time zone for the requested user. |
| `user.totalSessionCount` | number | Total number of sessions for the requested user. |
| `user.userId` | string | Unique identifier for the requested Focusmate user. |

## Native endpoint

Through the native Focusmate API, this operation is `GET /users/:userId` (base URL `https://api.focusmate.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-partner-profile.md) for the provider-specific parameters and requirements.

