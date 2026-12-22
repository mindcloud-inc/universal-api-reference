# Instructure: Get Current User Profile

Retrieves the current user profile from Instructure Canvas.

```
POST https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-current-user-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instructure `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-current-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-current-user-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "avatarUrl": "https://example.com",
      "calendar": {
        "ics": "https://example.com"
      },
      "effectiveLocale": "string",
      "id": 1,
      "k5User": true,
      "loginId": "string",
      "name": "Ava Chen",
      "primaryEmail": "ava@example.com",
      "shortName": "Ava Chen",
      "sortableName": "Ava Chen",
      "timeZone": "string",
      "useClassicFontInK5": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarUrl` | string |  |
| `calendar.ics` | string |  |
| `effectiveLocale` | string |  |
| `id` | number |  |
| `k5User` | boolean |  |
| `loginId` | string |  |
| `name` | string |  |
| `primaryEmail` | string |  |
| `shortName` | string |  |
| `sortableName` | string |  |
| `timeZone` | string |  |
| `useClassicFontInK5` | boolean |  |

## Native endpoint

Through the native Instructure API, this operation is `GET /users/self/profile` (base URL `https://canvas.instructure.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user-profile.md) for the provider-specific parameters and requirements.

